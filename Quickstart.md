
# About build modes
Debug and Release builds are pretty different in terms of runtime CPU/RAM overhead. If we leave compiler optimization out of scope, then the code that is sent to compiler may differ a lot, most of the code is covered in assertion statements, debug/trace logging, timers, some of internal structures are completely different for different builds. That is to make debug build as informative as possible in terms of bug tracking.

## Debug build
Assertion statements. They are everywhere, if any of them fail then execution will be stopped by SIGTRAP, error log will be printed out and it will contain: file, line, function, stacktrace and statement. Assertions are hard contract rules that must be met otherwise there is no meaning in contract execution. This system helps a lot when debugging. _VI_ASSERT()_ is highly recommended for use pretty much everywhere.

Performance timers. Submillisecond performance matters for game engine or CPU intensive apps, this way we can measure hot paths and see where the stutter is without any other tool. Timers will warn you whenever the execution time of a scope has exceeded it's constraints by printing out to the console timer-based stacktrace. Timers are used on all IO functions and potentially CPU intensive functions. Use _VI_MEASURE()_.

Asynchronous watchers. These are used for deferred tasks, for example HTTP request could be sent but the result was never used, memory could be leaked. Transaction to database could be sent from one thread and response could be received from the other thread but time it took could be way more that it should have taken. Watchers are assigned to every promise and socket. Use _VI_WATCH()_ and _VI_WATCH_AT()_.

Memory tracking. Every possible to reach bit of heap allocation will be tracked in debug build, if something was not released at the end of program, it will be logged with appropriate source of origin. However it does not mean full stacktrace, this could be too wasteful even  for debug build. Instead it is used as an indication for higher level memory analysis tool.

Intensive logging. Framework supports debug/trace logs, they are called this way because they should not be used in release mode (at least for fully tested app). Debug logs are low level reports of what essentially happens under the hood, tracing logs are used for deepest analysis, they log every IO operation such as file read/write, crypto operations, etc.

## Release build
Pretty much all of that functionally gets removed. You can however still use debug and trace logs. Some structures will use less memory, less CPU and significantly less memory will be used overall.

# Quickstart
This example shows a simple console application with different message types.

```cpp
// This header file includes only library init/deinit and core module
#include <vitex/vitex.h>

using namespace Vitex::Core;

int main()
{
    // Library initialization, dependency
    // initialization can be configured using
    // using scope mask in the constructor,
    // default initialization preset = app mode
    Vitex::Runtime Scope;

    // Activate logging messages
    ErrorHandling::SetFlag(LogOption::Active, true);

    // Get or create a console singleton
    // you may just create a new Core::Console,
    // but it i recommend to use a singleton
    Console* Debug = Console::Get();

    // Show console, all logging messages will be colored
    Debug->Show();

    // Output trace message
    VI_TRACE("[app] test message (tracing)");

    // Output debug message
    VI_DEBUG("[app] test message (debugging)");

    // Output info message
    VI_INFO("[app] test message (OK)");

    // Output error/warning message
    VI_WARN("[app] test message (warning)");

    // Output error/fatal/failure message
    VI_ERR("[app] test message (error)");

    // Create a progress bar element that can be replaced with any content while maintaining old position
    uint64_t FastTask = Debug->CaptureElement();

    // Output some test text that is not part of logging system (won't be colored and won't call any log callbacks)
    Debug->WriteLine("Inline task: hello, world!");

    // Create a second progress bar element
    uint64_t SlowTask = Debug->CaptureElement();

    // Create a spinner element
    uint64_t Spinner = Debug->CaptureElement();

    // Emulate work for some time
    double Progress = 0.0;
    while (Progress < 100)
    {
        // Output a spinning progress bars
        Debug->SpinningElement(Spinner, "Waiting for tasks to finish...");
        Debug->SpinningProgressElement(SlowTask, Progress / 100.0, 0.6);

        double FastProgress = pow(Progress, 1.25);
        if (FastProgress <= 100.0)
            Debug->SpinningProgressElement(FastTask, FastProgress / 100.0, 0.6);
        else
            Debug->SpinningElement(FastTask, "Fast side task: awaiting slow side task");

        // Increase progress
        Progress += 0.75;

        // Wait to output slower
        std::this_thread::sleep_for(std::chrono::milliseconds(50));
        if (Progress / 0.75 == 60)
            Debug->WriteLine("Side tasks: still processing");
        else if (Progress / 0.75 == 100)
            Debug->WriteLine("Side tasks: almost done");
    }

    // Output successful finish status of work
    Debug->ReplaceElement(FastTask, "Fast side task: OK");
    Debug->ReplaceElement(SlowTask, "Slow side task: OK");
    Debug->ReplaceElement(Spinner, "All done");

    // Destroy the captured element
    Debug->FreeElement(FastTask);
    Debug->FreeElement(SlowTask);
    Debug->FreeElement(Spinner);

    // Output execution status
    Debug->WriteLine("Side tasks: done");

    // Tell console to read some input
    // we don't really need it but this way
    // we can stop the execution
    Debug->Read(1);

    // Release console, it will also clear
    // the singleton
    Debug->Release();

    // Framework supports mixed reference counting,
    // this way you can simply release objects with
    // standard delete or you can use AddRef/Release,
    // depends on your needs, so it is okay to:
    //     delete Debug;
    // I recommend you to use Release whenever it's
    // possible, there are also VI_RELEASE and VI_CLEAR
    // macros to safely release objects. VI_CLEAR also
    // makes object nullptr.

    return 0;
}
```