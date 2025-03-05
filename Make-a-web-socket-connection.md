# Websocket example
You can use [this](https://github.com/PsichiX/simple-websocket-echo-server) websocket echo server or any other to test the program. Following program shows how to make HTTP upgrade request for websocket and lifetime management using non-blocking sockets:

```cpp
#include <vitex/vitex.h>
#include <vitex/network/http.h>

using namespace vitex::core;
using namespace vitex::network;

int main()
{
    vitex::runtime scope;
    {
        // basically, same stuff we did in http request example
        console* debug = console::get();
        debug->show();

        schedule::desc policy = schedule::desc(2);

        schedule* queue = schedule::get();
        queue->start(policy);

        coasync<void>([debug, queue]() -> promise<void>
        {
            // i don't really know any free and online
            // websocket server that we can connect to,
            // so i suppose that you are running a
            // websocket server locally on 8080 port
            auto address = coawait(dns::get()->lookup_deferred("127.0.0.1", "8080", dns_type::connect));

            // destination websockets, it is recommended to
            // set socket timeout to zero which means
            // no timeout
            http::client* client = new http::client(0);
            if (address && coawait(client->connect_async(*address)))
            {
                // here we are requesting a websocket context
                // it will be created if it was not already
                http::web_socket_frame* web_socket = client->get_web_socket();

                // connect() is a callback that will be called
                // once after successful handshake, these
                // callback functions are accepting websocket
                // context, when you are done processing websocket
                // event, you must call next() function that will
                // continue to resolve websocket messages
                web_socket->connect = [debug, queue](http::web_socket_frame* frame)
                {
                    // connection established, log it
                    debug->write_line("[ws] connect");

                    // send some data to websocket server
                    // with text opcode. note: you can send
                    // only one message at a time, there is
                    // no message queue on socket side, but
                    // there actually is a message queue over
                    // websocket, most effective way to send
                    // messages is to send them one by one without
                    // queuing. message queue is used only in case
                    // if send() function was called twice from different
                    // threads
                    frame->send(std::string_view("Hello, world!"), http::web_socket_op::text, [](http::web_socket_frame* frame)
                    {
                        // call next() as soon as we are
                        // done processing this event
                        frame->next();
                    });
                };

                // disconnect() is a callback that will be called
                // once after one of parties requested close or reset
                web_socket->disconnect = [debug, queue, client](http::web_socket_frame* frame)
                {
                    // disconnect was requested, log it
                    debug->write_line("[ws] disconnect");

                    // process next action
                    frame->next();
                };

                // receive() is a callback that will be called every time we
                // receive a message (text, binary, continue, close, ping or pong),
                // callback returns boolean that when true indicates that call will
                // be handled fully by user including next() initiation otherwise if
                // we return false, then opcode will be handled automatically including
                // call to next() and, if needed, some specific response actions
                web_socket->receive = [debug](http::web_socket_frame* frame, http::web_socket_op opcode, const std::string_view& buffer)
                {
                    // check if we have received binary or text payload
                    if (opcode != http::web_socket_op::binary && opcode != http::web_socket_op::text)
                        return false;

                    // we have received some message, log it
                    debug->fwrite_line("[ws-msg] %.*s", (int)buffer.size(), buffer.data());

                    // process next action
                    frame->next();
                    return true;
                };

                // assign URI that we should use for
                // websocket connection
                http::request_frame request;
                request.location.assign("/");

                // request upgrade, this function returns
                // async boolean that will be resolved after
                // websocket connection is finished which means
                // that function result can be pending for hours
                // or it can return immediately (in case of error,
                // for example). in this example, graceful shutdown
                // will be initiated only if websocket server wants
                // a shutdown
                if (!coawait(client->upgrade(std::move(request))))
                    debug->write_line("[err] cannot make websocket handshake");
            }
            else
                debug->write_line("[err] cannot connect to host");

            // close websocket connection
            coawait(client->disconnect());

            // if you will to reuse this connection for
            // http requests (non-websocket) then you must
            // call downgrade() to release websocket context,
            // otherwise release() will destroy it (if any)
            client->release();

            // stop processing tasks
            queue->stop();
        });

        while (queue->is_active())
            std::this_thread::sleep_for(std::chrono::milliseconds(200));

        queue->release();
        debug->read(1);
        debug->release();
    }
    return 0;
}
```