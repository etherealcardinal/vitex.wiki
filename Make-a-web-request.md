# Requirements

+ **OpenSSL**

# Non-blocking requests with coroutines

Async request managment is not as simple as blocking. Here we have a multiplexer, it is used to process incoming sockets, if some non-blocking socket needs to read/write something and while this operation, it rejects, then it goes straight to multiplexer which uses some of polling methods like select, poll/WSAPoll, kqueue, epoll or iocp. When multiplexer receives a signal that informs about socket operation state, it notifies socket and make this operation, this goes until there are no more read/write requests from socket, if that happens Multiplexer just drops this socket. Management of async IO operations is based on callbacks, it's quite hard to make some complex logic out of it run smoothly, especially when debugging.
Following program shows how to make HTTP requests using non-blocking sockets:
```cpp
#include <mavi/mavi.h>
#include <mavi/core/network.h>
#include <mavi/network/http.h>

using namespace Mavi::Core;
using namespace Mavi::Network;

int main()
{
    Mavi::Initialize((uint32_t)Mavi::Preset::App);
    {
        Console* Debug = Console::Get();
        Debug->Show();

        // In async mode, minimal amount
        // of threads is 3, here we specify
        // only task worker threads not
        // including timer worker thread,
        // 1 thread for light tasks and 1
        // thread for heavy tasks
        Schedule::Desc Policy;
        Policy.SetThreads(2);

        // Here we acquire and start the
        // scheduler, it is a singleton
        // that will be created
        Schedule* Queue = Schedule::Get();
        Queue->Start(Policy);

        // this function will create all the
        // needed data for Network::Multiplexer,
        // we will use 1 event at most because
        // we have only one connection
        Multiplexer::Create(1);

        // Request a new coroutine that
        // returns nothing (void), function
        // passed in Coasync will be executed
        // randomly in first available thread
        // in scheduler's thread pool in this
        // case
        Coasync<void>([Debug, Queue]() -> Promise<void>
        {
            // Network::RemoteHost holds a readable address
            RemoteHost Address;
            // DNS hostname or ip-address
            Address.Hostname = "jsonplaceholder.typicode.com";
            // Port, usually for https we use 443, for http 80
            Address.Port = 443;
            // Indicate that we want SSL support
            Address.Secure = true;

            // HTTP::RequestFrame holds data about future
            // request such as version, method, URI, headers,
            // cookies, query and other
            HTTP::RequestFrame Request;
            // Select needed route on remote server, default
            // HTTP version is 1.1 and default method is GET
            Request.URI.assign("/posts/1");

            // HTTP::ResponseFrame holds data about
            // server's response, but only headers section
            HTTP::ResponseFrame* Response;

            // Create a client with 5000 ms read/write timeout
            HTTP::Client* Client = new HTTP::Client(5000);
            // Connect to remote server with our hostname (async = true)
            if (Coawait(Client->Connect(&Address, true)) < 0)
            {
                // For this example we assume that server is online
                Debug->WriteLine("[err] cannot connect to host");
                goto Stop;
            }

            // Coawait for response frame
            Response = Coawait(Client->Send(std::move(Request)));
            if (!Response->IsOK())
            {
                // For this example we assume that server would respond with code between [200, 400)
                Debug->fWriteLine("[err] response %i %s", (int)Response->StatusCode, std::to_string(Response->StatusCode).c_str());
                goto Stop;
            }

            // Consume response body and save it in memory,
            // this function can return false in case of body
            // corruption or if body is too big and needs to
            // be saved in to file
            if (!Coawait(Client->Consume()))
            {
                // For this example we assume that server responds with small enough and valid body
                Debug->WriteLine("[err] cannot consume response body");
                goto Stop;
            }

            // If body was fetched then we write it out to console,
            // note response buffer is a vector<char>
            Debug->WriteLine(Response->Content.GetText());
        Stop:
            // Close HTTP connection,
            // if you forget about it,
            // close will be called in
            // destructor but it will
            // most propably be blocking
            Coawait(Client->Close());
            // Destroy HTTP client
            Client->Release();
            // Stop scheduler and break main loop
            Queue->Stop();

            CoreturnVoid; // Needed for compatibility between stack-based and generator-based coroutines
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
    Mavi::Uninitialize();

    return 0;
}
```

# Blocking streams

In case if you just want to load a file from local storage, remote storage, or compressed .gz file and don't care about thread blocking then use \<OS::File\> API. Beware: WebStream is read-only.
```cpp
#include <mavi/mavi.h>
#include <mavi/core/network.h>

using namespace Mavi::Core;
using namespace Mavi::Network;

int main()
{
    Mavi::Initialize((uint32_t)Mavi::Preset::App);
    {
        Console* Debug = Console::Get();
        Debug->Show();

        Multiplexer::Create(); // We still need to initialize networking APIs to read from sockets, if you don't read from remote stream then you don't have to do that.
        String Data = OS::File::ReadAsString("https://jsonplaceholder.typicode.com/posts/1"); // Will block for: DNS resolve, connect, write, read and disconnect
        Debug->WriteLine(Data);

        Debug->Read(1);
        Debug->Release();
    }
    Mavi::Uninitialize();
    return 0;
}
```