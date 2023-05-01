# Requirements

None

# Example

This program shows how to make a hello world app:

```cpp
// This header file includes only library init/deinit and core module
#include <mavi/mavi.h>

using namespace Mavi::Core;

int main()
{
    // Library initialization, first we put a feature
    // mask or a preset that defines what features should
    // be initialized
    Mavi::Initialize((uint32_t)Mavi::Preset::App);
    {
        // Get or create a console singleton
        // you may just create a new Core::Console,
        // but it is recommended to use a singleton
        Console* Debug = Console::Get();

        // Show console, all logging messages will be colored
        Debug->Show();

        // Output debug message
        VI_DEBUG("[app] a debug message");

        // Output info message
        VI_INFO("[app] an informational message");

        // Output error/warning message
        VI_WARN("[app] a warning message");

        // Output error/fatal/failure message
        VI_ERR("[app] an error message");

        // Output some test text that is not part of logging system (won't be colored and won't call any log callbacks)
        Debug->WriteLine("Hello, world!");

        // Tell console to read some input
        // we don't really need it but this way
        // we can stop the execution
        Debug->Read(1);

        // Release console, it will also clear
        // the singleton
        Debug->Release();

        // Mavi supports mixed reference counting,
        // this way you can simply release objects with
        // standard delete or you can use AddRef/Release,
        // depends on your needs, so it is okay to:
        //     delete Debug;
        // I recommend you to use Release whenever it's
        // possible, there are also VI_RELEASE and VI_CLEAR
        // macros to safely release objects. VI_CLEAR also
        // makes object nullptr.
    }
    // Library deinitialization
    Mavi::Uninitialize();

    return 0;
}
```