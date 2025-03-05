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
// this header file includes only library init/deinit and core module
#include <vitex/vitex.h>

using namespace vitex::core;

int main()
{
    vitex::runtime scope;
    /* global allocator */
    {
        /* c-style allocations */
        char* buffer1 = memory::allocate<char>(sizeof(char) * 16); // allocate 16 bytes of type char
        memory::deallocate(buffer1); // deallocate 16 bytes of type char

        /* object allocations */
        std::string* buffer2 = memory::init<std::string>();
        memory::deinit(buffer2);

        /* reference allocations */
        file_stream* stream = new file_stream();
        stream->release(); // release if no references are left

        /*
            standard allocator replacement:
            some standard container types are aliased with custom allocator,
            if VI_ALLOCATOR is enabled then everything that this container
            will allocate would go through memory::allocate/free
        */
        vector<char> data1; // this could be an alias to std::vector
        data1.reserve(64);
    }

    /*
        local allocator

        basically it works absolutely the same way as global
        allocator. local allocator uses global allocator to
        allocate/deallocate memory. it does not use any
        synchronization primitives and does not actually
        free any memory, only allocates. memory that it
        has allocated should be used only in some specific
        scope without any contention. average performance
        advantage is about 10x over general purpose allocator
        meaning less than 4ns compared to 40ns malloc speed.
    */
    {
        /* create a local allocator with 1024 bytes of preallocated storage */
        allocators::linear_allocator allocator(1024);

        size_t iterations = 0;
        while (iterations++ < 16)
        {
            ualloc<allocators::linear_allocator> unique(allocator); // bind local allocator to current scope
            /* we can allocate more memory than allocator has, it will restructure internal buffers accordingly */
            char* buffer = memory::allocate<char>(sizeof(char) * 1024 * 16);
            memory::deallocate(buffer);

            /*
                after the end of ualloc scope it will reset the local allocator and shrink internal buffers from
                multiple memory chunks to single big chunk if needed
            */
        }

        // allocator will free internal buffers here
    }

    /*
        references

        most of the classes inherit from reference<> template class
        which includes 32 bit atomic reference counter and flag used
        mostly by scripting vm however it is also used in native code
        quite a lot. by design it is a class created by heap allocations
        however you may use most ref classes as stack allocated objects,
        these references support standard copy and move operations
        however their atomic counters and flags will be unaffected.
    */
    {
        /* reference heap allocations */
        file_stream* stream1 = new file_stream();
        file_stream* stream2 = new file_stream();
        file_stream* stream3 = new file_stream();
        memory::release(stream1); // check if not null, then release and make nullptr if no references are left
        stream2->add_ref(); // add a reference to this object
        stream2->release(); // release a reference to this object
        stream2->release(); // release if no references are left
        delete stream3; // release always (unsafe)

        /* reference stack allocations */
        file_stream stream4;
    }
    return 0;
}
```