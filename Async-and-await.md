# Requirements

+ **OpenSSL**

# Async/await example

This program shows how to make a async/await based app:

```cpp

#include <vitex/vitex.h>
#include <vitex/core/compute.h> // Will add compute module (cryptographic, trigonometry, physics functions)

using namespace Vitex::Core;
using namespace Vitex::Compute;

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
    Vitex::Runtime Scope;
    // Show the Console
    Console* Debug = Console::Get();
    Debug->Show();

    // Make scheduler work singlethreaded
    Schedule::Desc Policy;
    Policy.Parallel = false;

    // Start scheduler
    Schedule* Queue = Schedule::Get();
    Queue->Start(Policy);

    // Why is this Coasync<T> wrapping required? For C++17 or older
    // it will guarantee execution inside a fiber, for
    // C++20 or newer it will preserve lifetime of captured
    // and local variables - otherwise they will be destroyed
    // after first suspension (!). Also you must explicitly
    // specify return type of callback otherwise it will not
    // be cross standard compatible. As you see if you wrap
    // top level of the execution context into Coasync<T>, other
    // functions such as SetTimeout will not require wrapping,
    // however if you do call Coasync<T> inside another Coasync<T>
    // then latest call will be executed in place if context switch
    // was not required by second argument of the function.
    auto Future = Coasync<uint64_t>([Debug]() -> Promise<uint64_t>
    {
        // For C++20 and newer:
        // Coawait = co_await
        // Coreturn = co_return
        // For C++17 and older:
        // Coawait = function<>
        // Coreturn = return

        auto Start = Schedule::GetClock();
        Debug->WriteLine("[timeout] 1 -> 1000ms");
        Coawait(SetTimeout(1000));

        Debug->WriteLine("[timeout] 2 -> 500ms");
        Coawait(SetTimeout(500));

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

    return 0;
}
```