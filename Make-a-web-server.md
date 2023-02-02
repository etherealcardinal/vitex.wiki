# Requirements

+ **OpenSSL**

# Non-blocking HTTP server that responds with "Hello, World!"

Following program shows how to create a simple HTTP server that can for example process API requests.
```cpp
#include <tomahawk/tomahawk.h>
#include <tomahawk/core/engine.h> // Will add engine module (application top-level functions)
#include <tomahawk/core/network.h> // Will add network module (raw protocol socket functions)
#include <tomahawk/network/http.h> // Will add HTTP module (HTTP/WS client/server functions)
#include <csignal>

using namespace Tomahawk::Core;
using namespace Tomahawk::Engine;
using namespace Tomahawk::Network;

class MyApp : public Application
{
private:
    HTTP::Server* Server;

public:
    explicit MyApp(Desc* Conf) : Application(Conf), Server(nullptr)
    {
        // Show console to see any
        // outputs.
        Console::Get()->Show();

        // Capture Ctrl+C event to close
        // the app gracefully.
        signal(SIGINT, [](int)
        {
            // Clear signal to ensure
            // not calling it again.
            signal(SIGINT, nullptr);

            // Stop currently active app.
            Application::Get()->Stop();
        });
    }
    void Initialize() override
    {
        // MapRouter is special router for HTTP server
        // it can route requests to different sites from
        // different listeners. It also contains basic
        // connection configurations including SSL data.
        HTTP::MapRouter* Router = TH_NEW(HTTP::MapRouter);

        // Listen to http://127.0.0.1:8080 from all hosts (*),
        // every listener can also be bound to specific Host
        // requested by HTTP connection.
        Router->Listen("127.0.0.1", 8080);
        
        // Sites are also bound to Host header of HTTP
        // connection, here we specify that this site
        // will be used if there are no other matches
        // just like we bound listener.
        HTTP::SiteEntry* Site = Router->Site("*");

        // Every GET request will be routed to this
        // callback.
        Site->Get("/", [](HTTP::Connection* Base)
        {
            // There are two ways to handle HTTP connections,
            // this is the easy way where we just specify output
            // status, headers and content, then all the async stuff
            // will be done automatically. Another way to do it
            // is to use connection's Stream field that can
            // send and receive data. This way you can manually
            // operate with network. Anyway you must call any
            // finish function on connection when you are done
            // but when you wrote response manually to stream just
            // don't specify status code so Finish function
            // won't send anything.

            // Set content type to text/plain, default is binary stream,
            // this functions does not send any data.
            Base->Response.SetHeader("Content-Type", "text/plain");

            // Add data to output content, this function also
            // does not send any data, just prepares it.
            Base->Response.PutBuffer("Hello, World!");

            // Finish is used to tell that we successfully
            // processed the request. Error means same but
            // request it self was not satisfied. Break
            // means we cannot finish request because of
            // network error, timeout, reset or other cause.
            // Note: after call to any of these functions
            // we must not use that connection afterwards.
            return Base->Finish(200);
        });

        // Set logging callback, it is called when request was
        // processed in any way, Base is root route: "/"
        Site->Base->Callbacks.Access = [](HTTP::Connection* Base)
        {
            TH_DEBUG("[myapp] %i %s \"%s%s%s\" -> %s / %llub (%llu ms)",
                Base->Response.StatusCode,
                Base->Request.Method,
                Base->Request.Where.c_str(),
                Base->Request.Query.empty() ? "" : "?",
                Base->Request.Query.c_str(),
                Base->RemoteAddress,
                Base->Stream->Outcome,
                Base->Info.Finish - Base->Info.Start);
            return true;
        };

        // Create new HTTP server.
        Server = new HTTP::Server();

        // Configure it using prepared router,
        // configuration might fail in some
        // cases mainly caused by directories
        // that were chosen so we must check it
        // before continuing. Also router and
        // all resources that it allocated
        // will be freed automatically. You
        // can't call this function when server
        // is active (not thread safe)
        if (!Server->Configure(Router))
        {
            TH_ERR("[myapp] cannot prepare server");
            return Stop();
        }

        // Listen for connections, this function
        // does not block and can also fail for
        // some reason, mainly permissions related.
        if (!Server->Listen())
        {
            TH_ERR("[myapp] cannot listen for connection");
            return Stop();
        }

        TH_INFO("[myapp] listening for http://127.0.0.1:8080");
    }
    void CloseEvent() override // Called before destructor, when scheduler is still active
    {
        TH_CLEAR(Server); // Release server here otherwise we could get stuck because scheduler won't be active
    }
};

int main()
{
    Tomahawk::Initialize((uint64_t)Tomahawk::Preset::App);
    {
        Application::Desc Interface;
        Interface.Usage = (size_t)ApplicationSet::NetworkSet;
        Interface.Daemon = true; // Daemon is just mode where Dispatch() or Publish() are not used at all so we reduce CPU load by ignoring them

        auto* App = new MyApp(&Interface);
        App->Start();
        TH_RELEASE(App);
    }
    Tomahawk::Uninitialize();

    return 0;
}
```