# Non-blocking HTTP server that responds with "Hello, World!"
Following program shows how to create a simple HTTP server that can process API requests.

```cpp
#include <vitex/vitex.h>
#include <vitex/network/http.h> // will add http module (http/ws client/server functions)

using namespace vitex::core;
using namespace vitex::network;

int main()
{
    vitex::runtime scope;
    {
        // bind a ctrl+c signal listener that will stop the scheduler
        os::process::bind_signal(signal_code::SIG_INT, [](int)
        {
            // cleanup signal listener
            os::process::rebind_signal(signal_code::SIG_INT);

            // shutdown scheduler
            schedule::get()->stop();
        });

        // show a console and logging output
        console* debug = console::get();
        error_handling::set_flag(log_option::active, true);
        debug->show();

        // map_router is a special router for http server
        // it can route requests from different listeners.
        // it also contains basic connection configurations
        // including SSL data.
        http::map_router* router = new http::map_router();

        // listen to http://127.0.0.1:8080 from all hosts (*),
        // every listener can also be bound to specific host
        // requested by http connection.
        router->listen("127.0.0.1", "8080").expect("listener binding error");

        // every GET request will be routed to this callback.
        router->get("/", [](http::connection* base)
        {
            // there are two ways to handle http connections,
            // this is the easy way where we just specify output
            // status, headers and content, then all the async stuff
            // will be done automatically. another way to do it
            // is to use connection's stream field that can
            // send and receive data. this way you can manually
            // operate with network. function named next will finish
            // processing this request and will go to the next one.
            // connection also includes functions that may be used
            // for receiving the body and sending response in chunks
            // either by using chunked encoding or by streaming known
            // body size.

            // set content type to text/plain, default is binary stream,
            // this functions does not send any data.
            base->response.set_header("Content-Type", "text/plain");

            // add data to output content, this function also
            // does not send any data, just prepares it.
            base->response.content.assign("Hello, world!");

            // next is used to tell that we have successfully
            // processed the request. abort means the same but
            // request it self was not satisfied or it can
            // mean that we cannot finish request because of
            // network error, timeout, reset or other cause.
            // NOTE: after call to any of these functions
            // we must not use that connection afterwards.
            return base->next(200);
        });

        // set logging callback, it is called when request was
        // processed in any way, base is root route: "/"
        router->base->callbacks.access = [](http::connection* base)
        {
            auto address = base->get_peer_ip_address();
            VI_INFO("[http] %i %s \"%s%s%s\" -> %s / %llub (%llu ms)",
                base->response.status_code,
                base->request.method,
                base->request.referrer.c_str(),
                base->request.query.empty() ? "" : "?",
                base->request.query.c_str(),
                address ? address->c_str() : "[peer lost]",
                base->stream->outcome,
                base->info.finish - base->info.start);
            return true;
        };

        // create new http server instance using unique_ptr impl.
        uptr<http::server> server = new http::server();

        // configure it using prepared router,
        // configuration might fail in some
        // cases mainly caused by directories
        // that were chosen so we must check it
        // before continuing. also router and
        // all resources that it allocated
        // will be freed automatically. you
        // can't call this function when server
        // is active (not thread safe)
        server->configure(router).expect("configuration error");

        // listen for connections, this function
        // does not block and can also fail for
        // some reason, mainly permissions related.
        server->listen().expect("listen queue error");
        VI_INFO("[http] listening for http://127.0.0.1:8080");

        // initialize a default scheduling policy and
        // bind the ping callback. this callback can
        // be used to allow scheduler to take over
        // the initiator thread until shutdown gets
        // requested. if ping functions returns false
        // then scheduler will release acquired thread
        schedule::desc policy;
        policy.ping = []() { return true; };

        // start scheduling tasks (will block)
        schedule* queue = schedule::get();
        queue->start(policy);

        // when scheduler stops working
        // http server will shutdown, all
        // remaining connections without
        // awaiting for responses.
    }
    return 0;
}
```