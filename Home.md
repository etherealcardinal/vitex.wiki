# Tutorials

### Core
+ [Quickstart](https://github.com/romanpunia/vitex/wiki/Quickstart)
+ [Coroutines](https://github.com/romanpunia/vitex/wiki/Coroutines)
+ [Promises](https://github.com/romanpunia/vitex/wiki/Async-and-await)
+ [Generators](https://github.com/romanpunia/vitex/wiki/Generators)
+ [Expectations](https://github.com/romanpunia/vitex/wiki/Expectations)
+ [Sheduler](https://github.com/romanpunia/vitex/wiki/Sheduler-debugging-example)
+ [Allocators](https://github.com/romanpunia/vitex/wiki/Memory-allocators)

### Network
+ [HTTP Server](https://github.com/romanpunia/vitex/wiki/Make-a-web-server)
+ [HTTP Client](https://github.com/romanpunia/vitex/wiki/Make-a-web-request)
+ [HTTP Web Sockets](https://github.com/romanpunia/vitex/wiki/Make-a-web-socket-connection)

### Engine
+ [Window](https://github.com/romanpunia/vitex/wiki/Create-a-window)
+ [Quads](https://github.com/romanpunia/vitex/wiki/First-quad)
+ [Scene](https://github.com/romanpunia/vitex/wiki/Game-scene)
+ [3D Grid](https://github.com/romanpunia/vitex/wiki/3D-grid-test)
+ [GUI](https://github.com/romanpunia/vitex/wiki/GUI-usage-example)

# Debug vs. Release
Debug and Release builds are pretty different in terms of runtime CPU/RAM overhead. If we leave compiler optimization out of scope, then the code that is sent to compiler may differ a lot, most of the code is covered in assertion statements, debug/trace logging, timers, some of internal structures are completely different for different builds. That is to make debug build as informative as possible in terms of bug tracking.

## Debug build
Assertion statements. They are everywhere, if any of them fail then execution will be stopped by SIGTRAP, error log will be printed out and it will contain: file, line, function, stacktrace and statement. Assertions are hard contract rules that must be met otherwise there is no meaning in contract execution. This system helps a lot when debugging. _VI_ASSERT()_ and _VI_ASSERT_V()_ are highly recommended for use pretty much everywhere.

Performance timers. Submillisecond performance matters for game engine or CPU intensive apps, this way we can measure without any other tool hot paths and see where the stutter is. Timers will warn you when ever execution time of a scope has exceeded it's constraints by printing out to the console timer-based stacktrace. Timers are used on most IO functions and potentially CPU intensive functions. Use _VI_MEASURE()_.

Asynchronous watchers. These are used for deferred tasks, for example HTTP request could be sent but the result was never used, memory could be leaked. Transaction to database could be sent from one thread and response could be received from the other thread but time it took could be way more that it should have taken. Watchers are assigned to every promise at this point. Use _VI_WATCH()_ and _VI_WATCH_AT()_.

Memory tracking. Every possible to reach bit of heap allocation will be tracked in debug build, if something was not released at the end of program, it will be logged with appropriate source of origin. However it does not mean full stacktrace, this could be too wasteful for debug build. Instead it is used as a guide for higher level memory analysis tool.

Intensive logging. Framework supports debug/trace logs, they are called this way because they should not be used in release mode (at least for fully tested app). Debug logs low level logs that prints what essentially happens under the hood, tracing logs are used for deepest analysis, they log every IO operation on atomic level, such as file read/write, crypto operations, etc.

## Release build
Pretty much all of that functionally gets deleted. You still can use debug/trace logs but that's all. Some objects will use less memory, less CPU and RAM will be used for the same job.


# Other stuff
There is also a [Sandbox app](https://github.com/romanpunia/sandbox) for this engine, it's a bit awkward but it does what it should. I didn't waste much time for GUI and UX/UI part of sandbox app, so as is. To build any of apps made with this engine from my repositories you need to clone them recursively. Also you can try out [Lynx web server](https://github.com/romanpunia/lynx) to see how it is managed, Lynx is **very simple in terms of project setup**.