# Sheduler example
WARNING: this example is CPU intensive. The following program performs as many tasks as possible and prints how many of them were executed:

```cpp
// This header file includes only library init/deinit and core module
#include <vitex/vitex.h>

using namespace Mavi::Core;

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
    // queue which applies a 10x performance boost on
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
    Policy.MaxRecycles = 1;

    // Start scheduling tasks
    Schedule* Queue = Schedule::Get();
    Queue->Start(Policy);

    // Create array of numbers and start a task
    // for each one of them
    Vector<uint64_t> Tasks;
    Tasks.resize(Queue->GetThreads(Difficulty::Sync));
    for (auto& Iterations : Tasks)
        Queue->SetTask(std::bind(&ExecuteDummyTask, &Iterations));

#ifndef NDEBUG
    // While we are in debug mode it could be
    // useful to print internal state of scheduler
    // which if used carefully might get a hint
    // at a problem with execution latencies,
    // available only in debug mode
    // PrintShedulerInternals(Debug, Queue);
#endif

    // Sleep for 10 seconds and then stop scheduling
    // tasks, this will deny any incoming tasks and
    // gracefully finish already enqueued tasks
    std::this_thread::sleep_for(std::chrono::milliseconds(10000));
    Queue->Stop();

    // Calculate final executions count
    uint64_t Iterations = 0;
    for (auto& Value : Tasks)
        Iterations += Value;

    // Print the results
    Debug->fWriteLine("executed %llu tasks over %llu threads", Iterations, (uint64_t)Tasks.size());
    Debug->ReadChar();
    return 0;
}

void PrintShedulerInternals(Console* Debug, Schedule* Queue)
{
    std::thread([Debug, Queue]() // Start a new detached thread (to avoid std::terminate)
    {
        std::map<std::thread::id, std::pair<bool, Schedule::ThreadMessage>> Threads; // Current state
        std::queue<Schedule::ThreadMessage> Enqueued; // Updates to current state
        std::mutex Mutex; // Synchronization

        Console* Debug = Console::Get();
        Queue->SetDebugCallback([&Enqueued, &Mutex](const Schedule::ThreadMessage& Data)
        {
            std::unique_lock<std::mutex> Unique(Mutex);
            Enqueued.push(Data); // Add update to queue (thread-safe)
        });

        while (Queue->IsActive()) // Will be active when sheduler is active
        {
            std::queue<Schedule::ThreadMessage> Pending; // Swap queues to unlock the mutex as fast as possible
            {
                std::unique_lock<std::mutex> Unique(Mutex);
                Pending.swap(Enqueued);
            }

            if (Pending.empty()) // Sleep for 10 ms if there are no updates
            {
                std::this_thread::sleep_for(std::chrono::milliseconds(10));
                continue;
            }

            while (!Pending.empty()) // Apply all updates to current state
            {
                auto& Data = Pending.front();
                if (Data.Thread != nullptr)
                {
                    auto& Thread = Threads[Data.Thread->Id];
                    Thread.second.State = Data.State;
                    Thread.second.Thread = Data.Thread;
                    Thread.second.Tasks += Data.Tasks; // Append tasks count
                    if (Data.Tasks > 0) // Set as updated if this thread has processed some tasks
                        Thread.first = true;
                }
                Pending.pop();
            }

            uint32_t Width = 0;
            Debug->Size(&Width, nullptr); // Get console width
            Debug->SetCursor(0, 0); // Set console cursor to start

            for (auto& Next : Threads)
            {
                const char* Type;
                switch (Next.second.second.Thread->Type) // Get thread name from type
                {
                    case Difficulty::Async:
                        Type = "ASYNC";
                        break;
                    case Difficulty::Sync:
                        Type = "SYNC";
                        break;
                    case Difficulty::Timeout:
                        Type = "TIMEOUT";
                        break;
                    default:
                        Type = "UNKNOWN";
                        break;
                }

                const char* State;
                switch (Next.second.second.State) // Get thread status and paint text with color dependant on the state
                {
                    case Schedule::ThreadTask::Spawn:
                        State = "SPAWN";
                        Debug->ColorBegin(StdColor::Gray);
                        break;
                    case Schedule::ThreadTask::EnqueueTimer:
                        State = "ENQUEUE (TIMER)";
                        Debug->ColorBegin(StdColor::Magenta);
                        break;
                    case Schedule::ThreadTask::EnqueueCoroutine:
                        State = "ENQUEUE (COROUTINE)";
                        Debug->ColorBegin(StdColor::Magenta);
                        break;
                    case Schedule::ThreadTask::EnqueueTask:
                        State = "ENQUEUE (TASK)";
                        Debug->ColorBegin(StdColor::Magenta);
                        break;
                    case Schedule::ThreadTask::ConsumeCoroutine:
                        State = "CONSUME (COROUTINE)";
                        Debug->ColorBegin(StdColor::DarkBlue);
                        break;
                    case Schedule::ThreadTask::ProcessTimer:
                        State = "PROCESS (TIMER)";
                        Debug->ColorBegin(StdColor::Green);
                        break;
                    case Schedule::ThreadTask::ProcessCoroutine:
                        State = "PROCESS (COROUTINE)";
                        Debug->ColorBegin(StdColor::Green);
                        break;
                    case Schedule::ThreadTask::ProcessTask:
                        State = "PROCESS (TASK)";
                        Debug->ColorBegin(StdColor::Green);
                        break;
                    case Schedule::ThreadTask::Awake:
                        State = "AWAKE";
                        Debug->ColorBegin(StdColor::Red);
                        break;
                    case Schedule::ThreadTask::Sleep:
                        State = Next.second.first ? "PROCESS" : "SLEEP";
                        Debug->ColorBegin(Next.second.first ? StdColor::Green : StdColor::Gray); // If has changed and went to sleep then paint green
                        break;
                    case Schedule::ThreadTask::Despawn:
                        State = "DESPAWN";
                        Debug->ColorBegin(StdColor::Gray);
                        break;
                    default:
                        State = "UNKNOWN";
                        Debug->ColorBegin(StdColor::Gray);
                        break;
                }

                String Line = Stringify::Text("THREAD [%s] %s -> %llu", Type, State, (uint64_t)Next.second.second.Tasks); // Make a line thread N
                while (Line.size() < Width - 1) // Depending on width of console add padding to replace old characters
                    Line.push_back(' ');

                Next.second.first = false; // Set thread as unchanged
                Debug->WriteLine(Line); // Write output
                Debug->ColorEnd(); // Stop text painting
            }

            Debug->FlushWrite(); // Flush writing
        }
        Queue->SetDebugCallback(nullptr); // Disable debug callback
    }).detach();
}
```