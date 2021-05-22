# Requirements
+ **OpenSSL**

## Blocking requests
Following program shows how to make HTTP requests using blocking sockets:
```cpp
#include <tomahawk/tomahawk.h>

using namespace Tomahawk::Core;
using namespace Tomahawk::Network;

int main()
{
    Tomahawk::Initialize();
    {
        Console* Debug = Console::Get();
        Debug->Show();

        // Network::Host holds a readable address
        Host Address;
        // DNS hostname or ip-address
        Address.Hostname = "jsonplaceholder.typicode.com";
        // Port, usually for https we use 443, for http 80
        Address.Port = 443;
        // Indicate that we want SSL support
        Address.Secure = true;

        // Create a client with 1000 ms read/write timeout
        HTTP::Client* Client = new HTTP::Client(1000);
        // Connect to remote server with our hostname, second
        // argument stands for async mode, we don't want that
        Client->Connect(&Address, false).Then<Async<HTTP::ResponseFrame*>>([=](int ErrorCode)
        {
            // HTTP::RequestFrame holds data about future
            // request such as version, method, URI, headers,
            // cookies, query and other
            HTTP::RequestFrame Request;
            // Copy wanted http version header
            strcpy(Request.Version, "HTTP/1.1");
            // Copy wanted http method
            strcpy(Request.Method, "GET");
            // Select needed route on remote server
            Request.URI.assign("/posts/1");

            // We will receive self and integer error code,
            // if any. Now we send request to remote server
            return Client->Send(&Request);
        }).Then<Async<HTTP::ResponseFrame*>>([=](HTTP::ResponseFrame* Response)
        {
            if (Response->StatusCode <= 0)
            {
                // So we got an error sending request or receiving response
                // from remote server, we will also get the logs from TH about it
                Debug->WriteLine("response error: " + std::to_string(Response->StatusCode));

                // Set return value to nullptr to indicate some error
                return Async<HTTP::ResponseFrame*>::Store(nullptr);
            }

            // All ok, read data received with maximum limit of
            // 1024 * 64 bytes (64 KB)
            return Client->Consume(1024 * 64);
        }).Await([=](HTTP::ResponseFrame* Response)
        {
            // Response->Buffer will be filled with content data,
            // it may be also empty
            if (Response != nullptr)
                Debug->WriteLine(std::string(Response->Buffer.data(), Response->Buffer.size()));
        });

        // The concept of async/await is implemented
        // here in such way that there are no exceptions
        // which makes it hard to handle errors to be
        // honest but keep in mind that this primitive
        // was created to handle as much parallel executions
        // as possible. Here we do some kind of chaining
        // where first step is to connect to server,
        // second is to send a request, third is to
        // process the response and if all is ok then
        // we go to step four where we write out the
        // response to a console window. Another thing
        // to mention is a Core::Schedule object which
        // manages parallel execution and task processing
        // if scheduler was created and is now executing,
        // then any async object that was created will
        // be processed in multithreaded environment.
        // We can stop this by calling Sync(true) method
        // on any Async object

        // Hold execution just to see the results
        Debug->Read(1);

        // Releasing the console
        Debug->Release();

        // Releasing client
        Client->Release();
    }
    // Library deinitialization
    Tomahawk::Uninitialize();

    return 0;
}
```

## Non-blocking requests

This example is a bit complex because async request managment is not as simple as blocking. Here we have a Multiplexer, it is used to process incoming sockets, if some non-blocking socket needs to read/write something and while this operation, it rejects, then it goes straight to Multiplexer which uses some of polling methods like select, poll/WSAPoll, kqueue, epoll or iocp. When Multiplexer receives a signal that informs about socket operation state, it notifies socket and make this operation, this goes until there are no more read/write requests from socket, if that happens Multiplexer just drops this socket. Management of async IO operations is based on callbacks, it's quite hard to make some complex logic out of it run smoothly, especially when debugging.
```cpp
#include <tomahawk/tomahawk.h>
#include <future>

using namespace Tomahawk::Core;
using namespace Tomahawk::Network;

int main()
{
    Tomahawk::Initialize();
    {
        Console* Debug = Console::Get();
        Debug->Show();

        // Here we acquire the scheduler,
        // it is a singleton that will be
        // created
        Schedule* Queue = Schedule::Get();

        // Pushing new task with Network::Multiplexer
        // to handle socket events, this function will
        // create all the needed data to multiplexer and
        // then shall put the sheduler task
        Multiplexer::Create(1, 1000);

        // Here we say that we want to
        // start a scheduler in async mode
        // meaning that we will create a
        // single thread for scheduler and
        // N threads (in this case 2) to
        // process other tasks
        Queue->Start(true, 2);

        Host Address;
        Address.Hostname = "jsonplaceholder.typicode.com";
        Address.Port = 443;
        Address.Secure = true;

        HTTP::Client* Client = new HTTP::Client(1000);
        Client->Connect(&Address, true).Then<Async<HTTP::ResponseFrame*>>([=](int ErrorCode)
        {
            HTTP::RequestFrame Request;
            strcpy(Request.Version, "HTTP/1.1");
            strcpy(Request.Method, "GET");
            Request.URI.assign("/posts/1");

            return Client->Send(&Request);
        }).Then<Async<HTTP::ResponseFrame*>>([=](HTTP::ResponseFrame* Response)
        {
            if (Response->StatusCode <= 0)
            {
                Debug->WriteLine("response error: " + std::to_string(Response->StatusCode));
                return Async<HTTP::ResponseFrame*>::Store(nullptr);
            }

            return Client->Consume(1024 * 64);
        }).Await([=](HTTP::ResponseFrame* Response)
        {
            if (Response != nullptr)
                Debug->WriteLine(std::string(Response->Buffer.data(), Response->Buffer.size()));

            // Stop scheduler to finish
            // the application lifecycle
            Queue->Stop();
        });

        // Make CPU do fancy job while awaiting for scheduler
        // to become inactive
        while (Queue->IsActive())
            std::this_thread::sleep_for(std::chrono::milliseconds(1));

        Debug->Read(1);
        Debug->Release();
        Client->Release();
        Queue->Release();
    }
    Tomahawk::Uninitialize();

    return 0;
}
```

## Non-blocking requests using coasync/coawait

```cpp
#include <tomahawk/tomahawk.h>
#include <future>

using namespace Tomahawk::Core;
using namespace Tomahawk::Network;

int main()
{
    Tomahawk::Initialize();
    {
        Console* Debug = Console::Get();
        Debug->Show();

        // Here we acquire the scheduler,
        // it is a singleton that will be
        // created
        Schedule* Queue = Schedule::Get();

        // Pushing new task with Network::Multiplexer
        // to handle socket events, this function will
        // create all the needed data to multiplexer and
        // then shall put the sheduler task
        Multiplexer::Create(256, 1000);

        // Here we say that we want to
        // start a scheduler in async mode
        // meaning that we will create a
        // single thread for scheduler and
        // N threads (in this case 2) to
        // process other tasks
        Queue->Start(true, 2);

        HTTP::Client* Client = new HTTP::Client(1000);
        Coasync([Client, Queue, Debug]()
        {
            Host Address;
            Address.Hostname = "jsonplaceholder.typicode.com";
            Address.Port = 443;
            Address.Secure = true;

            int ErrorCode = Coawait(Client->Connect(&Address, true));
            if (ErrorCode < 0)
            {
                Debug->WriteLine("connection error: " + std::to_string(ErrorCode));
                Queue->Stop();
                return; // Cannot establish connection, error out
            }

            // Here we will make 10 requests, if anything
            // goes wrong we stop and print some non-informative
            // error code
            for (uint32_t i = 0; i < 10; i++)
            {
                HTTP::RequestFrame Request;
                strcpy(Request.Version, "HTTP/1.1");
                strcpy(Request.Method, "GET");
                Request.URI.assign("/posts/" + std::to_string(i + 1));

                HTTP::ResponseFrame* Response = Coawait(Client->Send(&Request));
                if (Response->StatusCode <= 0)
                {
                    Debug->WriteLine("response error: " + std::to_string(Response->StatusCode));
                    Queue->Stop();
                    break;
                }

                Coawait(Client->Consume(1024 * 64));

                // ContentState is filled after call to Consume,
                // it contains load status such as loaded, not enough mem,
                // saved/wants to be saved, and other errors and states
                if (Request.ContentState == HTTP::Content_Corrupted)
                {
                    Debug->WriteLine("response error: corrupted response");
                    Queue->Stop();
                    break;
                }

                Debug->WriteLine("response from request #" + std::to_string(i));
                Debug->WriteLine(std::string(Response->Buffer.data(), Response->Buffer.size()));
                Cosleep(1000); // Sleep for 1000ms, this call performs timer-based sleep, not OS-based
            }

            Queue->Stop();
        });

        // Make CPU do fancy job while awaiting for scheduler
        // to become inactive
        while (Queue->IsActive())
            std::this_thread::sleep_for(std::chrono::milliseconds(1));

        Debug->Read(1);
        Debug->Release();
        Client->Release();
        Queue->Release();
    }
    Tomahawk::Uninitialize();

    return 0;
}
```
