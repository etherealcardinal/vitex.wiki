
# About build modes
Debug and Release builds are pretty different in terms of runtime CPU/RAM overhead. If we leave compiler optimization out of scope, then the code that is sent to compiler may differ a lot, most of the code is covered in assertion statements, debug/trace logging, timers, some of internal structures are completely different for different builds. That is to make debug build as informative as possible in terms of bug tracking.

## Debug build
Assertion statements. They are everywhere, if any of them fail then execution will be stopped by SIGTRAP, error log will be printed out and it will contain: file, line, function, stacktrace and statement. Assertions are hard contract rules that must be met otherwise there is no meaning in contract execution. This system helps a lot when debugging. _VI_ASSERT()_ is highly recommended for use pretty much everywhere.

Performance timers. Submillisecond performance matters for game engine or CPU intensive apps, this way we can measure hot paths and see where the stutter is without any other tool. Timers will warn you whenever the execution time of a scope has exceeded it's constraints by printing out to the console timer-based stacktrace. Timers are used on all IO functions and potentially CPU intensive functions. Use _VI_MEASURE()_.

Asynchronous watchers. These are used for deferred tasks, for example HTTP request could be sent but the result was never used, memory could be leaked. Transaction to database could be sent from one thread and response could be received from the other thread but time it took could be way more that it should have taken. Watchers are assigned to every promise and socket. Use _VI_WATCH()_ and _VI_WATCH_AT()_.

Memory tracking. Every possible to reach bit of heap allocation will be tracked in debug build, if something was not released at the end of program, it will be logged with appropriate source of origin. However it does not mean full stacktrace, this could be too wasteful even  for debug build. Instead it is used as an indication for higher level memory analysis tool. Note: debug allocator acquires exclusive lock on every allocation.

Intensive logging. Framework supports debug/trace logs, they are called this way because they should not be used in release mode (at least for fully tested app). Debug logs are low level reports of what essentially happens under the hood, tracing logs are used for deepest analysis, they log every IO operation such as file read/write, crypto operations, etc.

## Release build
Pretty much all of that functionally gets removed. You can however still use debug and trace logs. Some structures will use less memory, less CPU and significantly less memory will be used overall.

# Quickstart
This example shows a simple console application with different message types.

```cpp
// this header file includes only library init/deinit and core module
#include <vitex/vitex.h>

using namespace vitex::core;

int main()
{
    // library initialization, dependency
    // initialization can be configured using
    // using scope mask in the constructor,
    // default initialization preset = app mode
    vitex::runtime scope;

    // activate logging messages
    error_handling::set_flag(log_option::active, true);

    // get or create a console singleton
    // you may just create a new core::console,
    // but it i recommend to use a singleton
    console* debug = console::get();

    // show console, all logging messages will be colored
    debug->show();

    // output trace message
    VI_TRACE("[app] test message (tracing)");

    // output debug message
    VI_DEBUG("[app] test message (debugging)");

    // output info message
    VI_INFO("[app] test message (OK)");

    // output error/warning message
    VI_WARN("[app] test message (warning)");

    // output error/fatal/failure message
    VI_ERR("[app] test message (error)");

    // create a progress bar element that can be replaced with any content while maintaining old position
    uint64_t fast_task = debug->capture_element();

    // output some test text that is not part of logging system (won't be colored and won't call any log callbacks)
    debug->write_line("Inline task: hello, world!");

    // create a second progress bar element
    uint64_t slow_task = debug->capture_element();

    // create a spinner element
    uint64_t spinner = debug->capture_element();

    // emulate work for some time
    double progress = 0.0;
    while (progress < 100)
    {
        // output a spinning progress bars
        debug->spinning_element(spinner, "Waiting for tasks to finish...");
        debug->spinning_progress_element(slow_task, progress / 100.0, 0.6);

        double fast_progress = pow(progress, 1.25);
        if (fast_progress <= 100.0)
            debug->spinning_progress_element(fast_task, fast_progress / 100.0, 0.6);
        else
            debug->spinning_element(fast_task, "Fast side task: awaiting slow side task");

        // increase progress
        progress += 0.75;

        // wait to output slower
        std::this_thread::sleep_for(std::chrono::milliseconds(50));
        if (progress / 0.75 == 60)
            debug->write_line("Side tasks: still processing");
        else if (progress / 0.75 == 100)
            debug->write_line("Side tasks: almost done");
    }

    // output successful finish status of work
    debug->replace_element(fast_task, "Fast side task: OK");
    debug->replace_element(slow_task, "Slow side task: OK");
    debug->replace_element(spinner, "All done");

    // destroy the captured element
    debug->free_element(fast_task);
    debug->free_element(slow_task);
    debug->free_element(spinner);

    // output execution status
    debug->write_line("Side tasks: done");

    // tell console to read some input
    // we don't really need it but this way
    // we can stop the execution
    debug->read(1);

    // release console, it will also clear
    // the singleton
    debug->release();

    // framework supports mixed reference counting,
    // this way you can simply release objects with
    // standard delete or you can use add_ref/release,
    // depends on your needs, so it is okay-ish to:
    //     delete debug;
    // however note it bypasses reference counter
    // checks and may lead to use after free.

    return 0;
}
```