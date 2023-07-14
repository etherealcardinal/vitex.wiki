# Requirements
+ **D3D11**
+ **OpenGL**
+ **SDL2**

Debugging a sheduler may be useful in case of undesired behaviour of task execution. For example, when there is a task that blocks sheduler execution or produces too many sub-tasks. This won't be available when build type is NOT debug.

The following program shows a window and a console that outputs current scheduler state:

# Sheduler debugging example

```cpp
// This header file includes only library init/deinit and core module
#include <mavi/mavi.h>
#include <mavi/core/engine.h>

using namespace Mavi::Core;
using namespace Mavi::Compute;
using namespace Mavi::Engine;
using namespace Mavi::Graphics;
using namespace Mavi::Scripting;

class MyApp : public Application
{
public:
    explicit MyApp(Desc* Conf) : Application(Conf)
    {
    }
    virtual ~MyApp() = default;
    void Initialize() override
    {
        ErrorHandling::SetFlag(LogOption::Active, false); // Disable system log
        Schedule::Get()->SetTask([]() // Enqueue task that will be executed when scheduler becomes active
        {
            std::thread([]() // Start a new detached thread (to avoid std::terminate)
            {
                std::map<std::thread::id, std::pair<bool, Schedule::ThreadMessage>> Threads; // Current state
                std::queue<Schedule::ThreadMessage> Enqueued; // Updates to current state
                std::mutex Mutex; // Synchronization

                Console* Output = Console::Get(); // Show console
                Output->Show();

                Schedule* Queue = Schedule::Get(); // Set a thread debug callback
                Queue->SetDebugCallback([&Enqueued, &Mutex](const Schedule::ThreadMessage& Data)
                {
                    std::unique_lock<std::mutex> Unique(Mutex);
                    Enqueued.push(Data); // Add update to queue (thread-safe)
                });

                while (Queue->IsAvailable()) // Will be active when sheduler is active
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
                    Output->GetSize(&Width, nullptr); // Get console width
                    Output->SetCursor(0, 0); // Set console cursor to start

                    for (auto& Next : Threads)
                    {
                        const char* Type;
                        switch (Next.second.second.Thread->Type) // Get thread name from type
                        {
                            case Difficulty::Async:
                                Type = "ASYNC";
                                break;
                            case Difficulty::Simple:
                                Type = "SIMPLE";
                                break;
                            case Difficulty::Blocking:
                                Type = "BLOCKING";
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
                                Output->ColorBegin(StdColor::Gray);
                                break;
                            case Schedule::ThreadTask::EnqueueTimer:
                                State = "ENQUEUE (TIMER)";
                                Output->ColorBegin(StdColor::Magenta);
                                break;
                            case Schedule::ThreadTask::EnqueueCoroutine:
                                State = "ENQUEUE (COROUTINE)";
                                Output->ColorBegin(StdColor::Magenta);
                                break;
                            case Schedule::ThreadTask::EnqueueTask:
                                State = "ENQUEUE (TASK)";
                                Output->ColorBegin(StdColor::Magenta);
                                break;
                            case Schedule::ThreadTask::ConsumeCoroutine:
                                State = "CONSUME (COROUTINE)";
                                Output->ColorBegin(StdColor::DarkBlue);
                                break;
                            case Schedule::ThreadTask::ProcessTimer:
                                State = "PROCESS (TIMER)";
                                Output->ColorBegin(StdColor::Green);
                                break;
                            case Schedule::ThreadTask::ProcessCoroutine:
                                State = "PROCESS (COROUTINE)";
                                Output->ColorBegin(StdColor::Green);
                                break;
                            case Schedule::ThreadTask::ProcessTask:
                                State = "PROCESS (TASK)";
                                Output->ColorBegin(StdColor::Green);
                                break;
                            case Schedule::ThreadTask::Awake:
                                State = "AWAKE";
                                Output->ColorBegin(StdColor::Red);
                                break;
                            case Schedule::ThreadTask::Sleep:
                                State = Next.second.first ? "PROCESS" : "SLEEP";
                                Output->ColorBegin(Next.second.first ? StdColor::Green : StdColor::Gray); // If has changed and went to sleep then paint green
                                break;
                            case Schedule::ThreadTask::Despawn:
                                State = "DESPAWN";
                                Output->ColorBegin(StdColor::Gray);
                                break;
                            default:
                                State = "UNKNOWN";
                                Output->ColorBegin(StdColor::Gray);
                                break;
                        }

                        String Line = Stringify::Text("THREAD [%s] %s -> %llu", Type, State, (uint64_t)Next.second.second.Tasks); // Make a line thread N
                        while (Line.size() < Width - 1) // Depending on width of console add padding to replace old characters
                            Line.push_back(' ');

                        Next.second.first = false; // Set thread as unchanged
                        Output->WriteLine(Line); // Write output
                        Output->ColorEnd(); // Stop text painting
                    }

                    Output->FlushWrite(); // Flush writing
                }
                Queue->SetDebugCallback(nullptr); // Disable debug callback
            }).detach();
        });

        // This is optional to see how this interval is going to be executed
        Schedule::Get()->SetInterval(150, []() // Run once in 150 ms
        {
            std::this_thread::sleep_for(std::chrono::milliseconds(100)); // Sleep for 100 ms (work emulation)
        });
    }
    void Dispatch(Timer* Time) override
    {
        if (Activity->IsKeyDownHit(KeyCode::Escape))
            Stop();
    }
    void Publish(Timer* Time) override
    {
        Renderer->Clear(0, 0, 0);
        Renderer->ClearDepth();
        Renderer->Submit();
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        switch (NewState)
        {
            case WindowState::Resize:
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);
                break;
            case WindowState::Close:
                Stop();
                break;
        }
    }
};

int main()
{
    Application::Desc Interface;
    Interface.Activity.Centered = true;

    Mavi::Runtime Scope((uint32_t)Mavi::Preset::Game);
    return Application::StartApp<MyApp>(&Interface);
}
```