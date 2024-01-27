# Requirements

+ **OpenSSL**

# Non-blocking requests with coroutines

Async request managment is not as simple as blocking. Here we have a multiplexer, it is used to process incoming sockets, if some non-blocking socket needs to read/write something and while this operation, it rejects, then it goes straight to multiplexer which uses some of polling methods like select, poll/WSAPoll, kqueue, epoll or iocp. When multiplexer receives a signal that informs about socket operation state, it notifies socket and make this operation, this goes until there are no more read/write requests from socket, if that happens Multiplexer just drops this socket. Management of async IO operations is based on callbacks, it's quite hard to make some complex logic out of it run smoothly, especially when debugging.
Following program shows how to make HTTP requests using non-blocking sockets:
```cpp
#include <vitex/vitex.h>
#include <vitex/core/network.h>
#include <vitex/network/http.h>

using namespace Vitex::Core;
using namespace Vitex::Network;

int main()
{
    Vitex::Runtime Scope;
    {
        Console* Debug = Console::Get();
        Debug->Show();

        // In async mode, minimal amount
        // of threads is 3, here we specify
        // only task worker threads not
        // including timer worker thread,
        // 1 thread normal tasks
        Schedule::Desc Policy = Schedule::Desc(2);

        // Here we acquire and start the
        // scheduler, it is a singleton
        // that will be created
        Schedule* Queue = Schedule::Get();
        Queue->Start(Policy);

        // This is an optional socket caching singleton
        // that allows keep-alive behavior to actually
        // work like intended otherwise socket connections
        // will be closed after destruction or close
        // request. Just instantiate uplinks singleton and
        // it will start working automatically.
        /* Uplinks* Cache = Uplinks::Get(); */

        // Create a client with 5000 ms read/write timeout
        HTTP::Client* Client = new HTTP::Client(5000);

        // Request a new coroutine that
        // returns nothing (void), function
        // passed in Coasync will be executed
        // randomly in first available thread
        // in scheduler's thread pool in this
        // case
        Coasync<void>([Client, Queue, Debug]() -> Promise<void>
        {
            // Network::RemoteHost holds a readable address
            RemoteHost Address;
            // DNS hostname or ip-address
            Address.Hostname = "jsonplaceholder.typicode.com";
            // Port, usually for https we use 443, for http 80
            Address.Port = 443;
            // Indicate that we want SSL support
            Address.Secure = true;

            // Connect to remote server with our hostname (async = true)
            auto Connected = Coawait(Client->Connect(&Address, true));
            if (!Connected)
            {
                // For this example we assume that server is online
                Debug->WriteLine("[err] cannot connect to host: " + Connected.What());
                CoreturnVoid; // Needed for compatibility between stack-based and generator-based coroutines
            }

            // HTTP::RequestFrame holds data about future
            // request such as version, method, URI, headers,
            // cookies, query and other
            HTTP::RequestFrame Request;
            // Select needed route on remote server, default
            // HTTP version is 1.1 and default method is GET
            Request.URI.assign("/posts/1");

            // Coawait for response frame
            auto Future = Coawait(Client->Send(std::move(Request)));
            if (!Future)
            {
                // For this example we assume that server is online
                Debug->WriteLine("[err] cannot send the request: " + Future.What());
                CoreturnVoid;
            }

            HTTP::ResponseFrame* Response = *Future;
            if (!Response->IsOK())
            {
                // For this example we assume that server would respond with code between [200, 400)
                Debug->fWriteLine("[err] response %i %s", (int)Response->StatusCode, std::to_string(Response->StatusCode).c_str());
                CoreturnVoid;
            }

            // Consume response body and save it in memory,
            // this function can return false in case of body
            // corruption or if body is too big and needs to
            // be saved in to file
            if (!Coawait(Client->Download()))
            {
                // For this example we assume that server responds with small enough and valid body
                Debug->WriteLine("[err] cannot consume response body");
                CoreturnVoid;
            }

            // If body was fetched then we write it out to console,
            // note response buffer is a vector<char>
            Debug->WriteLine(Response->Content.GetText());
            CoreturnVoid;
        }).When([Client, Queue]()
        {
            // Close HTTP connection,
            // if you forget about it,
            // close will be called in
            // destructor but it will
            // most propably be a connection reset
            Client->Disconnect().When([Client, Queue](ExpectsSystem<void>&&)
            {
                // Destroy HTTP client
                Client->Release();
                // Stop scheduler and break main loop
                Queue->Stop();
            });
        });

        // Await for results
        while (Queue->IsActive())
            std::this_thread::sleep_for(std::chrono::milliseconds(200));

        // Destroy scheduler
        Queue->Release();
        // Hold execution just to see the results
        Debug->Read(1);
        // Destroy console
        Debug->Release();
    }
    return 0;
}
```

# Non-blocking requests with fetch API

Fetch API was implemented to simplify async requests to HTTP servers, it does share some similarities with JavaScript fetch API. It does everything that was done in previous example but under the hood. It has less control but is fully async. This example does not use coroutines because there is only one async invocation so it is more wise to just use a callback.
Following program shows how to make HTTP requests using non-blocking sockets with simplified API:
```cpp
#include <vitex/vitex.h>
#include <vitex/core/network.h>
#include <vitex/network/http.h>

using namespace Vitex::Core;
using namespace Vitex::Network;

int main()
{
    Vitex::Runtime Scope;
    {
        Console* Debug = Console::Get();
        Debug->Show();

        Schedule* Queue = Schedule::Get();
        Queue->Start(Schedule::Desc(2));

        HTTP::FetchFrame Options;
        Options.Timeout = 3000; // 3 seconds read/write timeout
        Options.MaxSize = 1024 * 1024; // Up to 1 mb response body will be stored in memory

        // Using fetch API (with all arguments), could be done using coroutines if needed
        HTTP::Fetch("https://jsonplaceholder.typicode.com/posts/1", "GET", Options).When([Debug, Queue](ExpectsSystem<HTTP::ResponseFrame>&& Response)
        {
            if (!Response)
                Debug->WriteLine("[err] cannot send request to remote server: " + Response.What());
            else if (Response->IsOK())
                Debug->WriteLine(Response->Content.GetText());
            else if (Response->IsUndefined())
                Debug->WriteLine("[err] cannot connect to remote server");
            else
                Debug->WriteLine("[err] remote server refused to respond");
            Queue->Stop();
        });

        while (Queue->IsActive())
            std::this_thread::sleep_for(std::chrono::milliseconds(200));

        Queue->Release();
        Debug->Read(1);
        Debug->Release();
    }
    return 0;
}
```

# Blocking streams

In case if you just want to load a file from local storage, remote storage, or compressed .gz file and don't care about thread blocking then use \<OS::File\> API. Beware: WebStream is read-only.
```cpp
#include <vitex/vitex.h>
#include <vitex/core/network.h>

using namespace Vitex::Core;
using namespace Vitex::Network;

int main()
{
    Vitex::Runtime Scope;
    {
        Console* Debug = Console::Get();
        Debug->Show();

        auto Data = OS::File::ReadAsString("https://jsonplaceholder.typicode.com/posts/1"); // Will block for: DNS resolve, connect, write, read and disconnect
        if (Data)
            Debug->WriteLine(*Data);
        else
            Debug->WriteLine("*not found*");

        Debug->Read(1);
        Debug->Release();
    }
    return 0;
}
```