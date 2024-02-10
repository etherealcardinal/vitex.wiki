# Sheduler example
WARNING: this example is CPU intensive. The following program performs as many tasks as possible and prints how many of them were executed:

```cpp
#include <vitex/vitex.h>

using namespace Vitex::Core;

void PrintShedulerInternals(Console* Debug, Schedule* Queue);
void ExecuteDummyTask(uint64_t* Iterations)
{
    // Increase the counter and retry
    ++(*Iterations);
    Schedule::Get()->SetTask(std::bind(&ExecuteDummyTask, Iterations));
}

int main()
{
    Vitex::Runtime Scope;
    // Show the Console
    Console* Debug = Console::Get();
    Debug->Show();

    // Multithreaded scheduling setup
    Schedule::Desc Policy;
    // If this value is non zero then scheduler
    // will enqueue incoming tasks in thread local
    // queue which applies over a 10x performance boost on
    // throughput, however this may present some
    // latencies if not used carefully: if task
    // could block the thread for extended time
    // period while enqueuing new tasks then
    // newly enqueued task could be executed with
    // a significant delay applied by parent task,
    // to resolve this issue use SetThreadRecycling
    // method to disable thread local queue while
    // executing long running tasks, Codefer and
    // Cotask are doing this exact thing to avoid
    // latency on long running tasks, this value
    // represents the size of thread local queue
    Policy.MaxRecycles = 64;

    // Start scheduling tasks
    Schedule* Queue = Schedule::Get();
    Queue->Start(Policy);

    // Create array of numbers and start a task
    // for each one of them
    Vector<uint64_t> Tasks;
    Tasks.resize(Queue->GetThreads(Difficulty::Sync));

    auto Time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
    for (auto& Iterations : Tasks)
        Queue->SetTask(std::bind(&ExecuteDummyTask, &Iterations));

#if !defined(NDEBUG) && 0
    // While we are in debug mode it could be
    // useful to print internal state of scheduler
    // which if used carefully might get a hint
    // at a problem with execution latencies,
    // available only in debug mode
    std::thread Debugger(std::bind(&PrintShedulerInternals, Debug, Queue));
#endif

    // Sleep for 10 seconds and then stop scheduling
    // tasks, this will deny any incoming tasks and
    // gracefully finish already enqueued tasks
    std::this_thread::sleep_for(std::chrono::seconds(10));
    Queue->Stop();

    // Calculate final executions count
    uint64_t Iterations = 0;
    for (auto& Value : Tasks)
        Iterations += Value;

    // Print the results
    auto Diff = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch()) - Time;
    Debug->fWriteLine("task executions: %" PRIu64, Iterations);
    Debug->fWriteLine("kernel throughput: %.2f tps", 1000.0 * (double)Iterations / (double)Diff.count());
    Debug->fWriteLine("thread throughput: %.2f tptps", (1000.0 * (double)Iterations / (double)Diff.count()) / (double)Tasks.size());
    Debug->fWriteLine("test time: %" PRIu64 " ms", Diff.count());
    Debug->ReadChar();

#if !defined(NDEBUG) && 0
    // Join the debugging thread if possible
    if (Debugger.joinable())
        Debugger.join();
#endif

    return 0;
}

void PrintShedulerInternals(Console* Debug, Schedule* Queue)
{
    // A simple thread update message + state
    struct ThreadingMessage
    {
        std::thread::id Id = std::thread::id();
        const char* Type = "UNKNOWN";
        const char* State = "UNKNOWN";
        uint64_t Element = 0;
        size_t NewTasks = 0;
        size_t TotalTasks = 0;
        size_t Updates = 0;
        bool Busy = false;
    };

    // Current state
    std::map<std::thread::id, ThreadingMessage> Threads;
    // Pending updates to current state
    std::queue<ThreadingMessage> Incoming;
    // Applicable updates to current state
    std::queue<ThreadingMessage> Outgoing;
    // Synchronization
    std::mutex Mutex;

    Queue->SetDebugCallback([Queue, &Incoming, &Mutex](const Schedule::ThreadMessage& Data)
    {
        // Ignore destroyed threads
        if (!Queue->IsActive())
            return;

        // Build the message
        ThreadingMessage Message;
        Message.Id = Data.Thread->Id;
        Message.NewTasks = Data.Tasks;

        // Get thread name from type
        switch (Data.Thread->Type)
        {
            case Difficulty::Async:
                Message.Type = "async";
                break;
            case Difficulty::Sync:
                Message.Type = "sync";
                break;
            case Difficulty::Timeout:
                Message.Type = "timeout";
                break;
            default:
                break;
        }

        // Get thread status and paint text with color dependant on the state
        switch (Data.State)
        {
            case Schedule::ThreadTask::Spawn:
                Message.State = "spawn";
                break;
            case Schedule::ThreadTask::EnqueueTimer:
            case Schedule::ThreadTask::EnqueueCoroutine:
            case Schedule::ThreadTask::ConsumeCoroutine:
            case Schedule::ThreadTask::EnqueueTask:
                Message.State = "enqueue";
                break;
            case Schedule::ThreadTask::ProcessTimer:
            case Schedule::ThreadTask::ProcessCoroutine:
            case Schedule::ThreadTask::ProcessTask:
                Message.State = "dispatch";
                Message.Busy = true;
                break;
            case Schedule::ThreadTask::Awake:
                Message.State = "wakeup";
                break;
            case Schedule::ThreadTask::Sleep:
                Message.State = "sleep";
                break;
            case Schedule::ThreadTask::Despawn:
                Message.State = "despawn";
                break;
            default:
                break;
        }

        // Add update to queue (thread-safe)
        std::unique_lock<std::mutex> Unique(Mutex);
        Incoming.push(std::move(Message));
    });

    // Will be active until we suspend the scheduler
    while (Queue->IsActive() || !Incoming.empty() || !Outgoing.empty())
    {
        {
            // Swap the queues to get out of lock as fast as possible
            std::unique_lock<std::mutex> Unique(Mutex);
            Outgoing.swap(Incoming);
        }

        while (!Outgoing.empty())
        {
            // Apply all updates to current state
            auto& Data = Outgoing.front();
            auto& Thread = Threads[Data.Id];
            Thread.State = Queue->IsActive() ? Data.State : "despawn";
            Thread.Busy = Queue->IsActive() && Data.Busy;
            Thread.NewTasks = Data.NewTasks;
            Thread.TotalTasks += Thread.NewTasks;
            ++Thread.Updates;
            if (!Thread.Element)
            {
                Thread.Element = Debug->CaptureElement();
                Thread.Id = Data.Id;
                Thread.Type = Data.Type;
            }
            Outgoing.pop();
        }

        for (auto& Thread : Threads)
        {
            if (!Thread.second.Updates)
                continue;

            // Show thread latest updated state
            String Id = OS::Process::GetThreadId(Thread.second.Id);
            String State = Stringify::Text("%s %s %s in %" PRIu64 " steps --- %" PRIu64 " dispatches, %" PRIu64 " executions",
                Thread.second.Type,
                Id.c_str(),
                Thread.second.State,
                (uint64_t)Thread.second.Updates,
                (uint64_t)Thread.second.NewTasks,
                (uint64_t)Thread.second.TotalTasks);
            if (Thread.second.Busy)
                Debug->SpinningElement(Thread.second.Element, State);
            else
                Debug->ReplaceElement(Thread.second.Element, State);
            Thread.second.Updates = 0;
        }

        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }

    // Disable debug callback
    Queue->SetDebugCallback(nullptr);
}
```