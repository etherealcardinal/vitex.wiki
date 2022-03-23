# Requirements
+ **OpenSSL**

# Options
You can use [this](https://github.com/PsichiX/simple-websocket-echo-server) websocket echo server or any other to test the program.

# Websocket example

Following program shows how to make HTTP upgrade request for websocket and lifetime management using non-blocking sockets:
```cpp
#include <tomahawk/tomahawk.h>
#include <future>

using namespace Tomahawk::Core;
using namespace Tomahawk::Network;

int main()
{
    Tomahawk::Initialize((uint32_t)Tomahawk::Preset::App);
    {
        // Basically, same stuff we did in HTTP request example
        Console* Debug = Console::Get();
        Debug->Show();

        Schedule::Desc Policy;
        Policy.SetThreads(2);

        Schedule* Queue = Schedule::Get();
        Queue->Start(Policy);

        Driver::Create(1);
        Queue->SetTask(&Driver::Multiplex, Difficulty::Heavy);

        Coasync([Debug, Queue]()
        {
            // I don't really know any free and online
            // websocket server that we can connect to,
            // so i suppose that you are running a
            // websocket server locally on 8080 port
            Host Address;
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
            std::this_thread::sleep_for(std::chrono::milliseconds(1));

        Queue->Release();
        Debug->Read(1);
        Debug->Release();
    }
    Tomahawk::Uninitialize();

    return 0;
}
```