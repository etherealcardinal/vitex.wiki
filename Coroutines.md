# Coroutines example
This program shows how to make a coroutine (fibers only) based app:

```cpp
#include <vitex/vitex.h>

using namespace vitex::core;

int main()
{
    vitex::runtime scope;
    // show the console
    console* debug = console::get();
    debug->show();

    // create a costate with default stack size of 64KB,
    // we can use coroutines only from thread where costate
    // was created, so if you want to use coroutines in
    // multithreaded environment, then you have to create
    // costate for every thread that wants to process
    // coroutines
    costate* state = new costate();

    // pop new coroutine, it will not be executed
    // until call to resume(coroutine*) or dispatch()
    coroutine* routine = state->pop([state, debug]()
    {
        // logs coroutine enter
        debug->write_line("coroutine-enter");

        // suspend (yield) execution and return to
        // caller by switching contexts
        state->suspend();

        // after this log line we will be automatically
        // returned to caller's context
        debug->write_line("coroutine-exit");
    });
    // optional return callback, called only once then gets reset
    routine->defer = [debug]()
    {
        // this line will be executed after coroutine calls suspend()
        debug->write_line("coroutine-suspend");
    };

    // here we about to start processing coroutines
    debug->write_line("main-enter");

    // resuming specific coroutine until
    // it has finished the execution
    while (state->resume(routine) != coexecution::finished) // while (state->dispatch())
    {
        // this line will be executed when execution is interrupted
        debug->write_line("main-dispatch");
    }

    // we are done processing coroutines
    debug->write_line("main-exit");

    // hold execution
    debug->read(1);

    // release memory, we can actually
    // push back coroutine to release it
    // by using push(coroutine*) method,
    // but here we don't really care, when
    // costate releases, it also releases
    // all coroutines that were popped
    state->release();
    debug->release();

    return 0;
}
```