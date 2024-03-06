# Non-blocking HTTP server that responds with "Hello, World!"
Following program shows how to create a simple HTTP server that can process API requests.

```cpp
#include <vitex/vitex.h>
#include <vitex/network/http.h> // Will add HTTP module (HTTP/WS client/server functions)

using namespace Vitex::Core;
using namespace Vitex::Network;

int main()
{
    Vitex::Runtime Scope;
    {
        // Bind a Ctrl+C signal listener that will stop the scheduler
        OS::Process::SetSignalCallback(Signal::SIG_INT, [](int)
        {
            // Cleanup signal listener
            OS::Process::SetSignalDefault(Signal::SIG_INT);

            // Shutdown scheduler
            Schedule::Get()->Stop();
        });

        // Show a console and logging output
        Console* Debug = Console::Get();
        ErrorHandling::SetFlag(LogOption::Active, true);
        Debug->Show();

        // MapRouter is a special router for HTTP server
        // it can route requests from different listeners.
        // It also contains basic connection configurations
        // including SSL data.
        HTTP::MapRouter* Router = new HTTP::MapRouter();

        // Listen to http://127.0.0.1:8080 from all hosts (*),
        // every listener can also be bound to specific Host
        // requested by HTTP connection.
        Router->Listen("127.0.0.1", "8080").Expect("listener binding error");

        // Every GET request will be routed to this callback.
        Router->Get("/", [](HTTP::Connection* Base)
        {
            // There are two ways to handle HTTP connections,
            // this is the easy way where we just specify output
            // status, headers and content, then all the async stuff
            // will be done automatically. Another way to do it
            // is to use connection's Stream field that can
            // send and receive data. This way you can manually
            // operate with network. Function named Next will finish
            // processing this request and will go to the next one.
            // Connection also includes functions that may be used
            // for receiving the body and sending response in chunks
            // either by using chunked encoding or by streaming known
            // body size.

            // Set content type to text/plain, default is binary stream,
            // this functions does not send any data.
            Base->Response.SetHeader("Content-Type", "text/plain");

            // Add data to output content, this function also
            // does not send any data, just prepares it.
            Base->Response.Content.Assign("Hello, World!");

            // Next is used to tell that we have successfully
            // processed the request. Abort means the same but
            // request it self was not satisfied or it can
            // mean that we cannot finish request because of
            // network error, timeout, reset or other cause.
            // NOTE: after call to any of these functions
            // we must not use that connection afterwards.
            return Base->Next(200);
        });

        // Set logging callback, it is called when request was
        // processed in any way, Base is root route: "/"
        Router->Base->Callbacks.Access = [](HTTP::Connection* Base)
        {
            auto Address = Base->GetPeerIpAddress();
            VI_INFO("[http] %i %s \"%s%s%s\" -> %s / %llub (%llu ms)",
                Base->Response.StatusCode,
                Base->Request.Method,
                Base->Request.Referrer.c_str(),
                Base->Request.Query.empty() ? "" : "?",
                Base->Request.Query.c_str(),
                Address ? Address->c_str() : "[peer lost]",
                Base->Stream->Outcome,
                Base->Info.Finish - Base->Info.Start);
            return true;
        };

        // Create new HTTP server instance.
        HTTP::Server* Server = new HTTP::Server();

        // Configure it using prepared router,
        // configuration might fail in some
        // cases mainly caused by directories
        // that were chosen so we must check it
        // before continuing. Also router and
        // all resources that it allocated
        // will be freed automatically. You
        // can't call this function when server
        // is active (not thread safe)
        Server->Configure(Router).Expect("configuration error");

        // Listen for connections, this function
        // does not block and can also fail for
        // some reason, mainly permissions related.
        Server->Listen().Expect("listen queue error");
        VI_INFO("[http] listening for http://127.0.0.1:8080");

        // Initialize a default scheduling policy and
        // bind the ping callback. This callback can
        // be used to allow scheduler to take over
        // the initiator thread until shutdown gets
        // requested. If ping functions returns false
        // then scheduler will release acquired thread
        Schedule::Desc Policy;
        Policy.Ping = []() { return true; };

        // Start scheduling tasks (will block)
        Schedule* Queue = Schedule::Get();
        Queue->Start(Policy);

        // When scheduler stops working
        // http server will shutdown all
        // remaining connections without
        // awaiting for responses.
        Memory::Release(Server);
    }
    return 0;
}
```