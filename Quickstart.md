This program shows how to make a hello world app:

```cpp
// This header file automatically includes everything
#include <tomahawk/tomahawk.h>

using namespace Tomahawk::Core;

int main()
{
    // Library initialization, first we put a feature
    // mask or a preset that defines what features should
    // be initialized, then we say how much memory we need
    // or if it can't be measured we tell it to use dynamic
    // allocations everywhere
    Tomahawk::Initialize(Tomahawk::TPreset_App, Tomahawk::TMem_Heap);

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
    Debug->Release();

    // Tomahawk supports mixed reference counting,
    // this way you can simply release objects with
    // standard delete or you can use AddRef/Release,
    // depends on your needs, so it is okay to:
    //     delete Debug;
    // I recommend you to use Release whenever it's
    // possible, there are also TH_RELEASE and TH_CLEAR
    // macros to safely release objects. TH_CLEAR also
    // makes object nullptr.
    // I must mention that TH uses internal mempool,
    // that is called by TH_MALLOC and TH_FREE, if
    // mempool is enabled then you will receive a
    // void* block or nullptr if there is not enough
    // memory in pool, otherwise it will use malloc/free,
    // use these functions to allocate memory, if you need
    // to allocate a class with constructor and destructor
    // then use TH_NEW and TH_DELETE, they will call
    // everything properly

    // Library deinitialization
    Tomahawk::Uninitialize();

    return 0;
}
```