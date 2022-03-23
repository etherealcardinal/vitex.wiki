# Requirements

+ **OpenSSL**

# Non-blocking requests with coroutines

Async request managment is not as simple as blocking. Here we have a multiplexer, it is used to process incoming sockets, if some non-blocking socket needs to read/write something and while this operation, it rejects, then it goes straight to multiplexer which uses some of polling methods like select, poll/WSAPoll, kqueue, epoll or iocp. When multiplexer receives a signal that informs about socket operation state, it notifies socket and make this operation, this goes until there are no more read/write requests from socket, if that happens Multiplexer just drops this socket. Management of async IO operations is based on callbacks, it's quite hard to make some complex logic out of it run smoothly, especially when debugging.
Following program shows how to make HTTP requests using non-blocking sockets:
```cpp
#include <tomahawk/tomahawk.h>
#include <future>

using namespace Tomahawk::Core;
using namespace Tomahawk::Network;

int main()
{
    Tomahawk::Initialize((uint32_t)Tomahawk::Preset::App);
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
        // needed data for Network::Driver,
        // we will use 1 event at most because
        // we have only one connection
        Driver::Create(1);

        // Pushing new task with Network::Driver
        // to handle socket events and timeouts,
        // this task may block so we push it to
        // heavy tasks category
        Queue->SetTask(&Driver::Multiplex, Difficulty::Heavy);

        // Request a new coroutine that
        // returns nothing (void), function
        // passed in Coasync will be executed
        // randomly in first available thread
        // in scheduler's thread pool in this
        // case
        Coasync([Debug, Queue]()
        {
            // Network::Host holds a readable address
            Host Address;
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

            // Create a client with 1000 ms read/write timeout
            HTTP::Client* Client = new HTTP::Client(1000);
            // Connect to remote server with our hostname, second
            // argument stands for async mode, in coasync we can
            // use Coawait to wait for Async<T> without blocking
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
            Debug->WriteLine(std::string(Response->Buffer.data(), Response->Buffer.size()));

        Stop:
            // Close HTTP connection,
            // if you forget about it,
            // close will be called in
            // destructor but it will
            // most propably be blocking
            Coawait(Client->Close());

            // Destroy HTTP client
            Client->Release();

            // Stop scheduler and break main
            // loop
            Queue->Stop();
        });

        // Make CPU do fancy job while awaiting for scheduler
        // to become inactive
        while (Queue->IsActive())
            std::this_thread::sleep_for(std::chrono::milliseconds(1));

        // Destroy scheduler
        Queue->Release();

        // Hold execution just to see the results
        Debug->Read(1);

        // Destroy console
        Debug->Release();
    }
    Tomahawk::Uninitialize();

    return 0;
}
```