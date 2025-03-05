# Async/await example
This program shows how to make a async/await based app:

```cpp
#include <vitex/vitex.h>

using namespace vitex::core;

promise<void> set_timeout(uint64_t timeout_ms)
{
    // placeholder constructed promise will always be pending
    promise<void> result;

    // set a timer for @timeout ms, promise<t> is reference countable, copy won't actually copy anything
    schedule::get()->set_timeout(timeout_ms, [result]() mutable
    {
        result.set(); // resolve promise when timer has expired
    });

    return result;
}

int main()
{
    vitex::runtime scope;
    // show the console
    console* debug = console::get();
    debug->show();

    // make scheduler work singlethreaded
    schedule::desc policy;
    policy.parallel = false;

    // start scheduler
    schedule* queue = schedule::get();
    queue->start(policy);

    // why is this coasync<t> wrapping required? destination c++17 or older
    // it will guarantee execution inside a fiber, for
    // c++20 or newer it will preserve lifetime of captured
    // and local variables - otherwise they will be destroyed
    // after first suspension (!). also you must explicitly
    // specify return type of callback otherwise it will not
    // be cross standard compatible. as you see if you wrap
    // top level of the execution context into coasync<t>, other
    // functions such as set_timeout will not require wrapping,
    // however if you do call coasync<t> inside another coasync<t>
    // then latest call will be executed in place if context switch
    // was not required by second argument of the function.
    auto future = coasync<uint64_t>([debug]() -> promise<uint64_t>
    {
        // destination c++20 and newer:
        // coawait = co_await
        // coreturn = co_return
        // destination c++17 and older:
        // coawait = function<>
        // coreturn = return

        auto start = schedule::get_clock();
        debug->write_line("[timeout] 1 -> 1000ms");
        coawait(set_timeout(1000));

        debug->write_line("[timeout] 2 -> 500ms");
        coawait(set_timeout(500));

        debug->write_line("[timeout] 3 -> 1000ms");
        coawait(set_timeout(1000));

        auto end = schedule::get_clock();
        coreturn (uint64_t)std::chrono::duration_cast<std::chrono::milliseconds>(end - start).count();
    }, true); // by specifying true value we enforce coroutine to be send to scheduler

    // start coasync/coawait testing
    debug->write_line("test start");

    // process incoming tasks while there are any
    while (queue->dispatch())
        std::this_thread::sleep_for(std::chrono::milliseconds(5));

    // this will block until result has been fetched
    uint64_t time_taken = future.get();
    debug->write_line("test time: " + to_string(time_taken) + "ms");

    // end testing
    debug->write_line("test end");

    // hold execution
    debug->read(1);

    // release memory
    queue->release();
    debug->release();

    return 0;
}
```