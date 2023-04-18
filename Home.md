# Tutorials

### Core
+ [Quickstart](https://github.com/romanpunia/edge/wiki/Quickstart)
+ [Coroutines](https://github.com/romanpunia/edge/wiki/Coroutines)
+ [Async and await](https://github.com/romanpunia/edge/wiki/Async-and-await)
+ [Sheduler debugging example](https://github.com/romanpunia/edge/wiki/Sheduler-debugging-example)

### Network
+ [Make a web server](https://github.com/romanpunia/edge/wiki/Make-a-web-server)
+ [Make a web request](https://github.com/romanpunia/edge/wiki/Make-a-web-request)
+ [Make a web socket connection](https://github.com/romanpunia/edge/wiki/Make-a-web-socket-connection)

### Engine
+ [Create a window](https://github.com/romanpunia/edge/wiki/Create-a-window)
+ [First quad](https://github.com/romanpunia/edge/wiki/First-quad)
+ [Game scene](https://github.com/romanpunia/edge/wiki/Game-scene)
+ [3D grid test](https://github.com/romanpunia/edge/wiki/3D-grid-test)
+ [GUI usage example](https://github.com/romanpunia/edge/wiki/GUI-usage-example)

# Memory management
There are no smart pointers used, instead raw pointers with reference counting are used. Unique<T> is just an alias for T* pointer, nothing more. Reference counting is used mostly for script engine virtual machine not for actual C++ code, you can use it within C++ if you want, every heap allocated object is based on Edge::Core::Reference. Still, implementation of unique pointer exists, it is designed for usage outside of library and can be safely used with custom allocators of Edge.

There are two basic rules of memory ownership:

* If function accepts a pointer argument like char* then it means that it will not delete it, it may only read or modify the contents. If function returns a pointer like char* then this pointer should not be deleted manually; in some cases manual deletion is considered OK (singletons, tree structures like Schema).
* If function accepts a pointer alias argument like Edge::Core::Unique<char> then it will delete it now or later (means ownership is lost). If function returns a pointer like Edge::Core::Unique<char> then this pointer should be deleted manually.

# Memory allocators
Edge supports custom allocators that mimic interface of malloc/free (note: realloc is not supported), it's main purpose is either to increase performance, reduce memory usage or increase amount of information about memory usage. Almost all heap allocations are going through Edge's custom allocator including standard library containers. Standard allocator can be replaced or left as is if convinience is important, because standard containers could be used with custom allocators they are redefined so that transition between different allocators are usually just a matter of an additional compiler definition.

Library relies on several third party providers, some of them implement such malloc/free interface that could be overriden by Edge, others don't. This applies some restrictions on Edge's allocator. It controls most of the memory but not all of it. Edge also manages memory that was requested before library initialization such as dynamic initialization memory (eg. global variable allocated memory). This memory is then transfered to custom allocator upon library initialization.

Lifetime of custom allocator is dependant on it's allocation strategy. For example, pool allocator will live for the entirety of application's lifetime, other allocators most probably will live until library deinitialization.

Edge has 3 builtin allocators:
* **Debug allocator**: _high overhead, measurably slow, very informative, high fragmentation._
* **Default allocator**: _zero overhead, fast, non-informative, measurable fragmentation._
* **Pool allocator**: _measurable memory overhead, very fast, non-informative, acceptable fragmentation, cache friendly._


# Other stuff
There is also a [Sandbox app](https://github.com/romanpunia/sandbox) for this engine, it's a bit awkward but it does what it should. I didn't waste much time for GUI and UX/UI part of sandbox app, so as is. To build any of apps made with this engine from my repositories you need to clone them and place in one folder with Edge clone, CMake will find edge automatically. Also you can try out [Lynx web server](https://github.com/romanpunia/lynx) to see how it is managed, Lynx is **very simple in terms of project setup**.