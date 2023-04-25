# Requirements

+ **OpenSSL**

# Async/await example

This program shows how to make a async/await based app:

```cpp
#include <edge/edge.h>
#include <edge/core/compute.h> // Will add compute module (cryptographic, trigonometry, physics functions)

using namespace Edge::Core;
using namespace Edge::Compute;

Promise<void> SetTimeout(uint64_t TimeoutMs)
{
    // Default constructed promise will always be pending
    Promise<void> Result;

    // Set a timer for @Timeout ms, Promise<T> is reference countable, copy won't actually copy anything
    Schedule::Get()->SetTimeout(TimeoutMs, [Result]() mutable
    {
        Result.Set(); // Resolve promise when timer has expired
    });

    return Result;
}

int main()
{
    Edge::Initialize((uint32_t)Edge::Preset::App);
    {
        // Show the Console
        Console* Debug = Console::Get();
        Debug->Show();

        // Make scheduler work singlethreaded
        Schedule::Desc Policy;
        Policy.Parallel = false;

        // Start scheduler
        Schedule* Queue = Schedule::Get();
        Queue->Start(Policy);

        // Start coasync task, it can be started
        // only when we have a working scheduler,
        // here we use Coasync<T> that returns Promise<T>,
        // for C++ older than 20 lambda will be executed
        // inside fiber based thread, otherwise it will
        // be executed as C++20 coroutine
        auto Future = Coasync<uint64_t>([Debug]() -> Promise<uint64_t>
        {
            // For C++20 and higher:
            // Coawait = co_await
            // Coreturn = co_return
            // For C++17 and below:
            // Coawait = function<>
            // Coreturn = return

            auto Start = Schedule::GetClock();
            Debug->WriteLine("[timeout] 1 -> 1000ms");
            Coawait(SetTimeout(1000));

            Debug->WriteLine("[timeout] 2 -> 500ms");
            Coawait(SetTimeout(1000));

            Debug->WriteLine("[timeout] 3 -> 1000ms");
            Coawait(SetTimeout(1000));

            auto End = Schedule::GetClock();
            Coreturn (uint64_t)std::chrono::duration_cast<std::chrono::milliseconds>(End - Start).count();
        });

        // Start coasync/coawait testing
        Debug->WriteLine("test start");

        // Process incoming tasks while there
        // are any
        while (Queue->Dispatch());

        // This will block until result has been fetched
        uint64_t TimeTaken = Future.Get();
        Debug->WriteLine("test time: " + ToString(TimeTaken) + "ms");

        // End testing
        Debug->WriteLine("test end");

        // Hold execution
        Debug->Read(1);

        // Release memory
        Queue->Release();
        Debug->Release();
    }
    Edge::Uninitialize();

    return 0;
}
```