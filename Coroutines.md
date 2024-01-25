# Requirements

None

# Coroutines example

This program shows how to make a coroutine (fibers only) based app:

```cpp
#include <vitex/vitex.h>

using namespace Vitex::Core;

int main()
{
    Vitex::Runtime Scope;
    // Show the Console
    Console* Debug = Console::Get();
    Debug->Show();

    // Create a Costate with default stack size of 64KB,
    // we can use coroutines only from thread where Costate
    // was created, so if you want to use coroutines in
    // multithreaded environment, then you have to create
    // Costate for every thread that wants to process
    // coroutines
    Costate* State = new Costate();

    // Pop new coroutine, it will not be executed
    // until call to Resume(Coroutine*) or Dispatch()
    Coroutine* Routine = State->Pop([State, Debug]()
    {
        // Logs coroutine enter
        Debug->WriteLine("coroutine-enter");

        // Suspend (yield) execution and return to
        // caller by switching contexts
        State->Suspend();

        // After this log line we will be automatically
        // returned to caller's context
        Debug->WriteLine("coroutine-exit");
    });
    // Optional return callback, called only once then gets reset
    Routine->Return = [Debug]()
    {
        // This line will be executed after coroutine calls Suspend()
        Debug->WriteLine("coroutine-suspend");
    };

    // Here we about to start processing coroutines
    Debug->WriteLine("main-enter");

    // Resuming specific coroutine until
    // it has finished the execution
    while (State->Resume(Routine) != Coexecution::Finished) // while (State->Dispatch())
    {
        // This line will be executed when execution is interrupted
        Debug->WriteLine("main-dispatch");
    }

    // We are done processing coroutines
    Debug->WriteLine("main-exit");

    // Hold execution
    Debug->Read(1);

    // Release memory, we can actually
    // push back coroutine to release it
    // by using Push(Coroutine*) method,
    // but here we don't really care, when
    // Costate releases, it also releases
    // all coroutines that were popped
    State->Release();
    Debug->Release();

    return 0;
}
```