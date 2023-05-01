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
        // Basically, same stuff we did in HTTP request example
        Console* Debug = Console::Get();
        Debug->Show();

        Schedule::Desc Policy;
        Policy.SetThreads(2);

        Schedule* Queue = Schedule::Get();
        Queue->Start(Policy);

        Multiplexer::Create(1);
        Coasync<void>([Debug, Queue]() -> Promise<void>
        {
            // I don't really know any free and online
            // websocket server that we can connect to,
            // so i suppose that you are running a
            // websocket server locally on 8080 port
            RemoteHost Address;
            Address.Hostname = "127.0.0.1";
            Address.Port = 8080;
            Address.Secure = false;

            // For websockets, it is recommended to
            // set socket timeout to zero which means
            // no timeout
            HTTP::Client* Client = new HTTP::Client(0);
            if (Coawait(Client->Connect(&Address, true)) >= 0)
            {
                // Here we are requesting a websocket context
                // it will be created if it was not already
                HTTP::WebSocketFrame* WebSocket = Client->GetWebSocket();

                // Connect() is a callback that will be called
                // once after successful handshake, these
                // callback functions are accepting websocket
                // context, when you are done processing websocket
                // event, you must call Next() function that will
                // continue to resolve websocket messages
                WebSocket->Connect = [Debug, Queue](HTTP::WebSocketFrame* Frame)
                {
                    // Connection established, log it
                    Debug->WriteLine("[ws] connect");

                    // Send some data to websocket server
                    // with text opcode. Note: you can send
                    // only one message at a time, there is
                    // no message queue on socket side, but
                    // there actually is a message queue over
                    // websocket, most effective way to send
                    // messages is to send them one by one without
                    // queuing. Message queue is used only in case
                    // if Send() function was called twice from different
                    // threads
                    Frame->Send("Hello, world!", 12, HTTP::WebSocketOp::Text, [](HTTP::WebSocketFrame* Frame)
                    {
                        // Call Next() as soon as we are
                        // done processing this event
                        Frame->Next();
                    });
                };

                // Disconnect() is a callback that will be called
                // once after one of parties requested close or reset
                WebSocket->Disconnect = [Debug, Queue, Client](HTTP::WebSocketFrame* Frame)
                {
                    // Disconnect was requested, log it
                    Debug->WriteLine("[ws] disconnect");

                    // Process next action
                    Frame->Next();
                };

                // Receive() is a callback that will be called every time we
                // receive a message (text, binary, continue, close, ping or pong),
                // callback returns boolean that when true indicates that call will
                // be handled fully by user including Next() initiation otherwise if
                // we return false, then opcode will be handled automatically including
                // call to Next() and, if needed, some specific response actions
                WebSocket->Receive = [Debug](HTTP::WebSocketFrame* Frame, HTTP::WebSocketOp Opcode, const char* Buffer, size_t Size)
                {
                    // Check if we have received binary or text payload
                    if (Opcode != HTTP::WebSocketOp::Binary && Opcode != HTTP::WebSocketOp::Text)
                        return false;

                    // We have received some message, log it
                    Debug->fWriteLine("[ws-msg] %.*s", (int)Size, Buffer);

                    // Process next action
                    Frame->Next();
                    return true;
                };

                // Assign URI that we should use for
                // websocket connection
                HTTP::RequestFrame Request;
                Request.URI.assign("/");

                // Request upgrade, this function returns
                // async boolean that will be resolved after
                // websocket connection is finished which means
                // that function result can be pending for hours
                // or it can return immediately (in case of error,
                // for example). In this example, graceful shutdown
                // will be initiated only if websocket server wants
                // a shutdown
                if (!Coawait(Client->Upgrade(std::move(Request))))
                    Debug->WriteLine("[err] cannot make websocket handshake");
            }
            else
                Debug->WriteLine("[err] cannot connect to host");

            // Close websocket connection
            Coawait(Client->Close());

            // If you will to reuse this connection for
            // HTTP requests (non-websocket) then you must
            // call Downgrade() to release websocket context,
            // otherwise Release() will destroy it (if any)
            Client->Release();

            // Stop processing tasks
            Queue->Stop();
        });

        while (Queue->IsActive())
            Multiplexer::Dispatch(200);

        Queue->Release();
        Debug->Read(1);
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