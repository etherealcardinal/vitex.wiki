# Requirements

None

# Coroutines example

This program shows how to make a coroutine based app:

```cpp
#include <tomahawk/tomahawk.h>

using namespace Tomahawk::Core;

int main()
{
    Tomahawk::Initialize((uint32_t)Tomahawk::Preset::App);
    {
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
        // untill call to Resume(Coroutine*), Resume()
        // or Dispatch
        Coroutine* Routine = State->Pop([Debug]()
        {
            // Logs coroutine enter
            Debug->WriteLine("coroutine-enter");

            // Suspend (yield) execution and return to
            // caller by switching contexts
            Cosuspend();

            // After this log line we will be automatically
            // returned to caller's context
            Debug->WriteLine("coroutine-exit");
        });

        // Here we about to start processing coroutines
        Debug->WriteLine("caller-enter");

        // Resuming specific coroutine until
        // it finished
        while (State->Resume(Routine) != -1)
        {
            // This line will be executed when coroutine
            // calls Cosuspend() or Suspend()
            Debug->WriteLine("coroutine-suspend");
        }

        // We are done processing coroutines
        Debug->WriteLine("caller-exit");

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
    }
    Tomahawk::Uninitialize();

    return 0;
}
```