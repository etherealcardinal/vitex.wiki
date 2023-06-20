# Tutorials

### Core
+ [Quickstart](https://github.com/romanpunia/mavi/wiki/Quickstart)
+ [Coroutines](https://github.com/romanpunia/mavi/wiki/Coroutines)
+ [Async and await](https://github.com/romanpunia/mavi/wiki/Async-and-await)
+ [Expectations](https://github.com/romanpunia/mavi/wiki/Expectations)
+ [Sheduler debugging example](https://github.com/romanpunia/mavi/wiki/Sheduler-debugging-example)
+ [Memory allocators](https://github.com/romanpunia/mavi/wiki/Memory-allocators)

### Network
+ [Make a web server](https://github.com/romanpunia/mavi/wiki/Make-a-web-server)
+ [Make a web request](https://github.com/romanpunia/mavi/wiki/Make-a-web-request)
+ [Make a web socket connection](https://github.com/romanpunia/mavi/wiki/Make-a-web-socket-connection)

### Engine
+ [Create a window](https://github.com/romanpunia/mavi/wiki/Create-a-window)
+ [First quad](https://github.com/romanpunia/mavi/wiki/First-quad)
+ [Game scene](https://github.com/romanpunia/mavi/wiki/Game-scene)
+ [3D grid test](https://github.com/romanpunia/mavi/wiki/3D-grid-test)
+ [GUI usage example](https://github.com/romanpunia/mavi/wiki/GUI-usage-example)

# Memory management
There are no smart pointers used, instead raw pointers with reference counting are used. _Unique<T>_ is just an alias for _T*_ pointer, nothing more. Reference counting is used mostly for script engine virtual machine not for actual C++ code, you can use it within C++ if you want, every heap allocated object is based on _Mavi::Core::Reference_. Still, implementation of unique pointer exists, it is designed for usage outside of library and can be safely used with custom allocators of Mavi.

Allocation/deallocation strategies on top of standard methods:
* **VI_MALLOC/VI_FREE**: Memory is allocated through custom allocator, can be used for anything but must be initialized in C style.
* **VI_NEW/VI_DELETE**: Uses custom allocator, can be used for RAII based objects, will be initialized and properly destroyed.
* **new/AddRef/Release/delete + VI_RELEASE/VI_CLEAR**: Object is based on _Mavi::Core::Reference_, created with _new T_, destroyed with _T->Release()_ or _delete T_, uses custom allocator.
* **Mavi::Core::UPtr\<T\>**: Utilizes one of three strategies above based on _T_, acts like _std::unique_ptr\<T\>_.

There are two basic rules of memory ownership:
* If function accepts a pointer argument like _char*_ then it means that it will not delete it, it may only read or modify the contents. If function returns a pointer like _char*_ then this pointer should not be deleted manually; in some cases manual deletion is considered OK (singletons, tree structures like Schema).
* If function accepts a pointer alias argument like _Mavi::Core::Unique<char>_ then it will delete it now or later (means ownership is lost). If function returns a pointer like _Mavi::Core::Unique<char>_ then this pointer should be deleted manually.

# Memory allocators
Mavi supports custom allocators that mimic interface of malloc/free (note: realloc is not supported), it's main purpose is either to increase performance, reduce memory usage or increase amount of information about memory usage. Almost all heap allocations are going through Mavi's custom allocator including standard library containers. Standard allocator can be replaced or left as is if convinience is important, because standard containers could be used with custom allocators they are redefined so that transition between different allocators are usually just a matter of an additional compiler definition.

Library relies on several third party providers, some of them implement such malloc/free interface that could be overriden by Mavi, others don't. This applies some restrictions on Mavi's allocator. It controls most of the memory but not all of it. Mavi also manages memory that was requested before library initialization such as dynamic initialization memory (eg. global variable allocated memory). This memory is then transfered to custom allocator upon library initialization.

Lifetime of custom allocator is dependant on it's allocation strategy. For example, pool allocator will live for the entirety of application's lifetime, other allocators most probably will live until library deinitialization.

Mavi has 3 built-in global allocators:
* **Debug allocator**: _high overhead, measurably slow, very informative, high fragmentation._
* **Default allocator**: _zero overhead, very fast, non-informative, measurable fragmentation._
* **Cached allocator**: _measurable memory overhead, very fast, non-informative, acceptable fragmentation, cache friendly._

Mavi also has 1 built-in local allocator:
* **Arena allocator**: thread local (inc. memory), very low memory overhead, fastest overall, low fragmentation.

# Debug vs. Release
Debug and Release builds for Mavi are pretty different in terms of runtime CPU/RAM overhead. If we leave compiler optimization out of scope, then the code that is sent to compiler may differ a lot, most of the code is covered in assertion statements, debug/trace logging, timers, some of internal structures are completely different for different builds. That is to make debug build as informative as possible in terms of bug tracking.

## Debug build
Assertion statements. They are everywhere, if any of them fail then execution will be stopped by SIGTRAP, error log will be printed out and it will contain: file, line, function, stacktrace and statement. Assertions are hard contract rules that must be met otherwise there is no meaning in contract execution. This system helps a lot when debugging. _VI_ASSERT()_ and _VI_ASSERT_V()_ are highly recommended for use pretty much everywhere.

Performance timers. Submillisecond performance matters for game engine or CPU intensive apps, this way we can measure without any other tool hot paths and see where the stutter is. Timers will warn you when ever execution time of a scope has exceeded it's constraints by printing out to the console timer-based stacktrace. Timers are used on most IO functions and potentially CPU intensive functions. Use _VI_MEASURE()_.

Asynchronous watchers. These are used for deferred tasks, for example HTTP request could be sent but the result was never used, memory could be leaked. Transaction to database could be sent from one thread and response could be received from the other thread but time it took could be way more that it should have taken. Watchers are assigned to every promise at this point. Use _VI_WATCH()_ and _VI_WATCH_AT()_.

Memory tracking. Every possible to reach bit of heap allocation will be tracked in debug build, if something was not released at the end of program, it will be logged with appropriate source of origin. However it does not mean full stacktrace, this could be too wasteful for debug build. Instead it is used as a guide for higher level memory analysis tool.

Intensive logging. Mavi supports debug/trace logs, they are called this way because they should not be used in release mode (at least for fully tested app). Debug logs low level logs that prints what essentially happens under the hood, tracing logs are used for deepest analysis, they log every IO operation on atomic level, such as file read/write, crypto operations, etc.

## Release build
Pretty much all of that functionally gets deleted. You still can use debug/trace logs but that's all. Some objects will use less memory, less CPU and RAM will be used for the same job.


# Other stuff
There is also a [Sandbox app](https://github.com/romanpunia/sandbox) for this engine, it's a bit awkward but it does what it should. I didn't waste much time for GUI and UX/UI part of sandbox app, so as is. To build any of apps made with this engine from my repositories you need to clone them recursively. Also you can try out [Lynx web server](https://github.com/romanpunia/lynx) to see how it is managed, Lynx is **very simple in terms of project setup**.