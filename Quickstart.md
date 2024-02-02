# Requirements

None

# Example

This program shows how to make a console based application with dynamic elements:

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