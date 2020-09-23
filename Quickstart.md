# Quickstart

This program shows how to make a hello world app:

```cpp
// This header file automatically includes everything
#include <tomahawk/tomahawk.h>

// Just to for simplicity
using namespace Tomahawk::Rest;

int main()
{
    // Library initialization
    Tomahawk::Initialize();

    // Get or create a console singleton
    // you may just create a new Rest::Console,
    // but it is recommended to use a singleton
    Console* Debug = Console::Get();

    // Show console
    Debug->Show();
	
    // Output some text
    Debug->WriteLine("Hello, world!");

    // Tell console to read some input
    // we don't really need it but this way
    // we can stop the execution
    Debug->Read(1);
	
    // Release console, it will also clear
    // the singleton
    delete Debug;

    // Tomahawk supports mixed reference counting,
    // this way you can simply release objects with
    // standard delete or you can use AddRef/Release,
    // depends on you needs, so it is okay to:
    //     Debug->Release();
    
    // Library deinitialization
    Tomahawk::Uninitialize();

    return 0;
}
```