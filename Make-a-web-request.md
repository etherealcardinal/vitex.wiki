# Requirements
+ **OpenSSL**

# Non-blocking requests with coroutines
Following program uses close to low level API for making HTTP requests. It has a lot of control over how the request is made and can use keep alive to reuse the connection. However, this API is quite complex in return for it's control, this makes it's use very rare.

```cpp
#include <vitex/vitex.h>
#include <vitex/network/http.h>

using namespace vitex::core;
using namespace vitex::network;

int main()
{
    vitex::runtime scope;
    {
        console* debug = console::get();
        debug->show();

        // in async mode, minimal amount
        // of threads is 3, here we specify
        // only task worker threads not
        // including timer worker thread,
        // 1 thread normal tasks
        schedule::desc policy = schedule::desc(2);

        // here we acquire and start the
        // scheduler, it is a singleton
        // that will be created
        schedule* queue = schedule::get();
        queue->start(policy);

        // this is an optional socket caching singleton
        // that allows keep-alive behavior to actually
        // work like intended otherwise socket connections
        // will be closed after destruction or close
        // request. just instantiate uplinks singleton and
        // it will start working automatically.
        /* uplinks::link_instance(); */

        // create a client with 5000 ms read/write timeout
        http::client* client = new http::client(5000);

        // request a new coroutine that
        // returns nothing (void), function
        // passed in coasync will be executed
        // randomly in first available thread
        // in scheduler's thread pool in this
        // case
        coasync<void>([client, queue, debug]() -> promise<void>
        {
            // try to resolve a domain name that we want to connect to and specify target port
            auto address = coawait(dns::get()->lookup_deferred("jsonplaceholder.typicode.com", "443", dns_type::connect));
            if (!address)
            {
                // destination this example we assume that server is online
                debug->write_line("[err] cannot resolve hostname: " + address.what());
                coreturn_void; // needed for compatibility between stack-based and generator-based coroutines
            }

            // connect to remote server with our hostname (use non-blocking sockets, use tls and verify up to 100 peers)
            auto connected = coawait(client->connect_async(*address, PEER_VERITY_DEFAULT));
            if (!connected)
            {
                // destination this example we assume that server is online
                debug->write_line("[err] cannot connect to host: " + connected.what());
                coreturn_void; // needed for compatibility between stack-based and generator-based coroutines
            }

            // http::request_frame holds data about future
            // request such as version, method, URI, headers,
            // cookies, query and other
            http::request_frame request;
            // select needed route on remote server, default
            // http version is 1.1 and default method is GET
            request.location.assign("/posts/1");

            // send request and fetch response body into memory,
            // this function can return error in case of body
            // corruption or if body is too big and needs to
            // be saved in to file
            auto fetched = coawait(client->send_fetch(std::move(request)));
            if (!fetched)
            {
                // destination this example we assume that server is online
                debug->write_line("[err] cannot send the request: " + fetched.what());
                coreturn_void;
            }

            http::response_frame* response = client->get_response();
            if (!response->is_ok())
            {
                // destination this example we assume that server would respond with code between [200, 400)
                debug->fwrite_line("[err] response %i %s", (int)response->status_code, std::to_string(response->status_code).c_str());
                coreturn_void;
            }

            // if body was fetched then we write it out to console,
            // note response buffer is a vector<char>
            debug->write_line(response->content.get_text());
            coreturn_void;
        }).when([client, queue]()
        {
            // close http connection,
            // if you forget about it,
            // close will be called in
            // destructor but it will
            // most propably be a connection reset
            client->disconnect().when([client, queue](expects_system<void>&&)
            {
                // destroy http client
                client->release();
                // stop scheduler and break main loop
                queue->stop();
            });
        });

        // await for results
        while (queue->is_active())
            std::this_thread::sleep_for(std::chrono::milliseconds(200));

        // destroy scheduler
        queue->release();
        // hold execution just to see the results
        debug->read(1);
        // destroy console
        debug->release();
    }
    return 0;
}
```

# Non-blocking requests with fetch API
Fetch API was implemented to simplify async requests to HTTP servers, it does share some similarities with JavaScript fetch API. It does everything that was done in previous example but under the hood. It has less control but is fully async. This example does not use coroutines because there is only one async invocation so it is more wise to just use a callback.

```cpp
#include <vitex/vitex.h>
#include <vitex/network/http.h>

using namespace vitex::core;
using namespace vitex::network;

int main()
{
    vitex::runtime scope;
    {
        console* debug = console::get();
        debug->show();

        schedule* queue = schedule::get();
        queue->start(schedule::desc(2));

        http::fetch_frame options;
        options.timeout = 3000; // 3 seconds read/write timeout
        options.max_size = 1024 * 1024; // up to 1 mb response body will be stored in memory

        // using fetch API (with all arguments), could be done using coroutines if needed
        http::fetch("https://jsonplaceholder.typicode.com/posts/1", "GET", options).when([debug, queue](expects_system<http::response_frame>&& response)
        {
            if (!response)
                debug->write_line("[err] cannot send request to remote server: " + response.what());
            else if (response->is_ok())
                debug->write_line(response->content.get_text());
            else if (response->is_undefined())
                debug->write_line("[err] cannot connect to remote server");
            else
                debug->write_line("[err] remote server refused to respond");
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

# Blocking streams
In case if you just want to load a file from local storage, remote storage, or compressed .gz file and don't care about thread blocking then use \<OS::File\> API. Beware: WebStream is read-only.

```cpp
#include <vitex/vitex.h>

using namespace vitex::core;

int main()
{
    vitex::runtime scope;
    {
        console* debug = console::get();
        debug->show();

        auto data = os::file::read_as_string("https://jsonplaceholder.typicode.com/posts/1"); // will block for: DNS resolve, connect, write, read and disconnect
        if (data)
            debug->write_line(*data);
        else
            debug->write_line("*not found*");

        debug->read(1);
        debug->release();
    }
    return 0;
}
```