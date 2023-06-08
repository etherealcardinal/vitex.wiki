# Requirements

None

# Example

This program shows how to use memory allocators:

```cpp
// This header file includes only library init/deinit and core module
#include <mavi/mavi.h>

using namespace Mavi::Core;

int main()
{
    Mavi::Initialize((uint32_t)Mavi::Preset::App);
    {
        /* Global allocator */
        {
            /* C-style allocations */
            char* Buffer1 = VI_MALLOC(char, sizeof(char) * 16); // Allocate 16 bytes of type char
            VI_FREE(Buffer1); // Deallocate 16 bytes of type char

            /* Object allocations */
            std::string* Buffer2 = VI_NEW(std::string);
            VI_DELETE(basic_string, Buffer2);

            /* Reference allocations */
            FileStream* Stream1 = new FileStream();
            FileStream* Stream2 = new FileStream();
            FileStream* Stream3 = new FileStream();
            VI_RELEASE(Stream1); // Check if not null and then release if no references are left
            Stream2->Release(); // Release if no references are left
            delete Stream3; // Release always even if someone uses it

            /*
                Standard allocator replacement:
                some standard container types are aliased with custom allocator,
                if VI_ALLOCATOR is enabled then everything that this container
                will allocate would go through VI_MALLOC/VI_FREE
            */
            Vector<char> Data1; // This COULD be an alias to std::vector
            Data1.reserve(64);
        }

        /*
            Local allocator

            Basically it works absolutely the same way as global
            allocator. Local allocator uses global allocator to
            allocate/deallocate memory. It does not use any
            synchronization primitives and does not actually
            free any memory, only allocates. Memory that it
            has allocated should be used only in some specific
            scope without any contention
        */
        {
            /* Create a local allocator with 1024 bytes of preallocated storage */
            ArenaAllocator Allocator(1024);

            size_t Iterations = 0;
            while (Iterations++ < 16)
            {
                UAlloc<ArenaAllocator> Unique(Allocator); // Bind local allocator to current scope
                /* We can allocate more memory than allocator has, it will restructure internal buffers accordingly */
                char* Buffer = VI_MALLOC(char, sizeof(char) * 1024 * 16);
                VI_FREE(Buffer);

                /*
                    After the end of UAlloc scope it will reset the local allocator and shrink internal buffers from
                    multiple memory chunks to single big chunk if needed
                */
            }
            
            // Allocator will free internal buffers here
        }
    }
    Mavi::Uninitialize();

    return 0;
}
```