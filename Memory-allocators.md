# Memory allocators
Vitex supports custom allocators that mimic interface of malloc/free (note: realloc is not supported), it's main purpose is either to increase performance, reduce memory usage or increase amount of information about memory usage. Almost all heap allocations are going through Vitex's custom allocator including standard library containers. Standard allocator can be replaced or left as is if convenience is important, because standard containers could be used with custom allocators they are redefined so that transition between different allocators are usually just a matter of an additional compiler definition.

Library relies on several third party providers, some of them implement such malloc/free interface that could be overriden by Vitex, others don't. This applies some restrictions on Vitex's allocator. It controls most of the memory but not all of it. Vitex also manages memory that was requested before library initialization such as dynamic initialization memory (eg. global variable allocated memory). This memory is then transferred to custom allocator upon library initialization.

Lifetime of custom allocator is dependent on it's allocation strategy. For example, pool allocator will live for the entirety of application's lifetime, other allocators most probably will live until library deinitialization.

Vitex has 3 built-in global allocators:
* **Debug allocator**: _high overhead, measurably slow, very informative, high fragmentation._
* **Default allocator**: _zero overhead, very fast, non-informative, measurable fragmentation._
* **Cached allocator**: _measurable memory overhead, very fast, non-informative, acceptable fragmentation, cache friendly._

Vitex also has 1 built-in local allocator:
* **Arena allocator**: thread local (inc. memory), very low memory overhead, fastest overall, low fragmentation.

# Example
This program shows how to use memory allocators:

```cpp
// This header file includes only library init/deinit and core module
#include <vitex/vitex.h>

using namespace Vitex::Core;

int main()
{
    Vitex::Runtime Scope;
    /* Global allocator */
    {
        /* C-style allocations */
        char* Buffer1 = VI_MALLOC(char, sizeof(char) * 16); // Allocate 16 bytes of type char
        VI_FREE(Buffer1); // Deallocate 16 bytes of type char

        /* Object allocations */
        std::string* Buffer2 = VI_NEW(std::string);
        VI_DELETE(basic_string, Buffer2);

        /* Reference allocations */
        FileStream* Stream = new FileStream();
        Stream->Release(); // Release if no references are left

        /*
            Standard allocator replacement:
            some standard container types are aliased with custom allocator,
            if VI_ALLOCATOR is enabled then everything that this container
            will allocate would go through VI_MALLOC/VI_FREE
        */
        Vector<char> Data1; // This could be an alias to std::vector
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
        scope without any contention. Average performance
        advantage is about 10x over general purpose allocator
        meaning less than 4ns compared to 40ns malloc speed.
    */
    {
        /* Create a local allocator with 1024 bytes of preallocated storage */
        Allocators::LinearAllocator Allocator(1024);

        size_t Iterations = 0;
        while (Iterations++ < 16)
        {
            UAlloc<Allocators::LinearAllocator> Unique(Allocator); // Bind local allocator to current scope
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

    /*
        References

        Most of the classes inherit from Reference<> template class
        which includes 32 bit atomic reference counter and flag used
        mostly by scripting VM however it is also used in native code
        quite a lot. By design it is a class created by heap allocations
        however you may use most ref classes as stack allocated objects,
        these references support standard copy and move operations
        however their atomic counters and flags will be unaffected.
    */
    {
        /* Reference heap allocations */
        FileStream* Stream1 = new FileStream();
        FileStream* Stream2 = new FileStream();
        FileStream* Stream3 = new FileStream();
        FileStream* Stream4 = new FileStream();
        VI_CLEAR(Stream1); // Check if not null, then release and make nullptr if no references are left
        VI_RELEASE(Stream2); // Check if not null and then release if no references are left
        Stream3->AddRef(); // Add a reference to this object
        Stream3->Release(); // Release a reference to this object
        Stream3->Release(); // Release if no references are left
        delete Stream4; // Release always (unsafe)

        /* Reference stack allocations */
        FileStream Stream5;
    }
    return 0;
}
```