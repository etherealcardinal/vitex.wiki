# Requirements
+ **OpenSSL**

## Blocking requests
Following program shows how to make HTTP requests using blocking sockets:
```cpp
// This header file automatically includes everything
#include <tomahawk/tomahawk.h>
#include <future>

// Just for simplicity
using namespace Tomahawk::Rest;
using namespace Tomahawk::Network;

int main()
{
    // Library initialization
    Tomahawk::Initialize();
    {
        // Getting the console
        Console* Debug = Console::Get();

        // Show console window
        Debug->Show();

        // Network::Host holds a readable address
        Host Address;
        // DNS hostname or ip-address
        Address.Hostname = "jsonplaceholder.typicode.com";
        // Port, usually for https we use 443, for http 80
        Address.Port = 443;
        // Indicate that we want SSL support
        Address.Secure = true;

        // HTTP::RequestFrame holds data about future
        // requrest such as version, method, URI, headers,
        // cookies, query and other
        HTTP::RequestFrame Request;
        // Copy wanted http version header
        strcpy(Request.Version, "HTTP/1.1");
        // Copy wanted http method
        strcpy(Request.Method, "GET");
        // Select needed route on remote server
        Request.URI.assign("/posts/1");

        // Create a client with 1000 ms read/write timeout
        HTTP::Client* Client = new HTTP::Client(1000);

        // Connect to remote server with our hostname
        Client->Connect(&Address, false, [&](SocketClient*, int)
        {
            // We will receive self and integer error code, if any

            // Send request to remote server
            Client->Send(&Request, [&](HTTP::Client*, HTTP::RequestFrame* Request, HTTP::ResponseFrame* Response)
            {
                // At this stage HTTP::ResponseFrame will be filled
                // with result of request, if StatusCode is less than
                // or equals to zero, it means that we got error parsing
                // or resolving response
                if (Response->StatusCode > 0)
                {
                    // All ok, read data received with maximum limit of
                    // 1024 * 64 bytes (64 KB)
                    Client->Consume(1024 * 64, [=](HTTP::Client* Client, HTTP::RequestFrame* Request, HTTP::ResponseFrame* Response)
                    {
                        // Response->Buffer will be filled with content data,
                        // it may be also empty
                        Debug->WriteLine(Response->Buffer);
                    });
                }
                else
                {
                    // So we got error sending request or receiving response
                    // from remote server, we will also get logs fron TH about it
                    Debug->WriteLine("response error: " + std::to_string(Response->StatusCode));
                }
            });
        });

        // Hold execution just to see the results
        Console::Get()->Read(1);

        // Releasing the console
        Console::Get()->Release();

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
// This header file automatically includes everything
#include <tomahawk/tomahawk.h>
#include <future>

// Just for simplicity
using namespace Tomahawk::Rest;
using namespace Tomahawk::Network;

// To determine when to stop event handling
static bool Finished = false;

int main()
{
    // Library initialization
    Tomahawk::Initialize();
    {
        // Getting the console
        Console* Debug = Console::Get();

        // Show console window
        Debug->Show();

        // Pushing new std::thread with Network::Multiplexer
        auto Thread = std::thread([]()
        {
            // Create a Multiplexer to handle one event max
            Multiplexer::Create(1);

            // Dispatch events until finished
            while (!Finished)
                Multiplexer::Dispatch();
        });

        // Network::Host holds a readable address
        Host Address;
        // DNS hostname or ip-address
        Address.Hostname = "jsonplaceholder.typicode.com";
        // Port, usually for https we use 443, for http 80
        Address.Port = 443;
        // Indicate that we want SSL support
        Address.Secure = true;

        // HTTP::RequestFrame holds data about future
        // requrest such as version, method, URI, headers,
        // cookies, query and other
        HTTP::RequestFrame Request;
        // Copy wanted http version header
        strcpy(Request.Version, "HTTP/1.1");
        // Copy wanted http method
        strcpy(Request.Method, "GET");
        // Select needed route on remote server
        Request.URI.assign("/posts/1");

        // Create a client with 1000 ms read/write timeout
        HTTP::Client* Client = new HTTP::Client(1000);

        // Connect to remote server with our hostname
        Client->Connect(&Address, true, [&](SocketClient*, int)
        {
            // We will receive self and integer error code, if any

            // Send request to remote server
            Client->Send(&Request, [&](HTTP::Client*, HTTP::RequestFrame* Request, HTTP::ResponseFrame* Response)
            {
                // At this stage HTTP::ResponseFrame will be filled
                // with result of request, if StatusCode is less than
                // or equals to zero, it means that we got error parsing
                // or resolving response
                if (Response->StatusCode > 0)
                {
                    // All ok, read data received with maximum limit of
                    // 1024 * 64 bytes (64 KB)
                    Client->Consume(1024 * 64, [=](HTTP::Client* Client, HTTP::RequestFrame* Request, HTTP::ResponseFrame* Response)
                    {
                        // Response->Buffer will be filled with content data,
                        // it may be also empty
                        Debug->WriteLine(Response->Buffer);

                        // Finish the request
                        Finished = true;
                    });
                }
                else
                {
                    // So we got error sending request or receiving response
                    // from remote server, we will also get logs fron TH about it
                    Debug->WriteLine("response error: " + std::to_string(Response->StatusCode));

                    // Finish the request
                    Finished = true;
                }
            });
        });

        // Make CPU do fancy job while awaiting for finish
        while (!Finished)
            std::this_thread::sleep_for(std::chrono::milliseconds(1));

        // Hold execution just to see the results
        Console::Get()->Read(1);

        // Releasing the console
        Console::Get()->Release();

        // Releasing client
        Client->Release();

        // Awaiting for event handing thread
        Thread.join();
    }
    // Library deinitialization
    Tomahawk::Uninitialize();

    return 0;
}
```
