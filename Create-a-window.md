# Requirements
+ **D3D11**
+ **OpenGL**
+ **SDL2**

The following program shows how to open a window with content managment and graphics device support, this example includes additional info about events, logging and graphics:

```cpp
// This header file automatically includes everything
#include <tomahawk/tomahawk.h>

// Just to for simplicity
using namespace Tomahawk::Rest;
using namespace Tomahawk::Audio;
using namespace Tomahawk::Compute;
using namespace Tomahawk::Engine;
using namespace Tomahawk::Network;
using namespace Tomahawk::Graphics;
using namespace Tomahawk::Script;

// Here we create a class inherited from Engine::Application,
// it will manage everything we need, you may also use the API
// without Application class
class MyApp : public Application
{
public:
    explicit MyApp(Desc* Conf) : Application(Conf)
    {
        // At this stage internal state is empty,
        // don't use inherited properties, we also
        // have Application::Desc class, it can be
        // used to configure external state
        
        // TH_INFO, TH_WARN and TH_ERROR are debugging
        // function that are used to log some info
        // they are working just like printf except that
        // they will fire logging callback, print file,
        // line, time and system possible error if any,
        // also they will print info directly to MSVC IDE,
        // if you are working there
        TH_INFO("[MyApp] initialization");
    }
    ~MyApp() override
    {
        // Internal properties will be released
        // automatically, just destroy your stuff
        TH_INFO("[MyApp] deinitialization");
    }
    void Initialize(Desc* Conf) override
    {
        // Internal state should be ready at this stage,
        // we can load some resources using Engine::ContentManager,
        // or configure Graphics::Activity (window) or anything else
        // for setup. By the way, here we can start some threads.
        // Using method Enqueue() we can tell engine to run some jobs
        // after initialization, it can also limit their frame rate to
        // some value. If something at this stage went wrong, we can
        // destroy the app by calling Restate() with Engine::ApplicationState_Terminated
        // there are also a few states, they are set automatically:
        //     ApplicationState_Terminated: close app as soon as possible.
        //     ApplicationState_Staging: resources are loading, don't update/render.
        //     ApplicationState_Singlethreaded: single core processing.
        //     ApplicationState_Multithreaded: parallel processing enabled.
        TH_INFO("[MyApp] loading some stuff...");
    }
    void ScriptHook(VMGlobal* Global) override
    {
        // This function will be called after initialization,
        // if you specified AngelScript support. Here we can
        // register VM interfaces using Script::VMGlobal object.
        // These interfaces are persistent for each Script::VMContext
        TH_INFO("[MyApp] registering my script API...");
    }
    void Update(Timer* Time) override
    {
        // This method will be called every frame. You will get
        // a Rest::Timer, it can be used to get elapsed time, delta
        // time, step time and other time-related stuff
		
        // Here we check if a key was pressed once,
        // in this case we check for Escape button,
        // if so, we tell our app to close.
        if (Activity->IsKeyDownHit(KeyCode_ESCAPE))
            Restate(ApplicationState_Terminated);
    }
    void Render(Timer* Time) override
    {
        // This is a render function that will be called after Update(),
        // here you can use Renderer that is Graphics::GraphicsDevice, if
        // you specified support for rendering function
		
        // Clear background color to black
        Renderer->Clear(0, 0, 0);
        // Clear depth-stencil buffer
        Renderer->ClearDepth();
        // Submit commands
        Renderer->Submit();
    }
    void KeyEvent(KeyCode Key, KeyMod Mod, int Virtual, int Repeat, bool Pressed) override
    {
        // This event will be received when any key was pressed,
        // with Key is an enumeration for available keys, Mod is
        // a special key that was pressed with Key like SHIFT and CTRL,
        // Virtual is a virtual mapping of a Key, Repeat indicates repeater
        // key and Pressed indicates the state of key
        TH_INFO("[MyApp] key was %s", Pressed ? "pressed" : "released");
    }
    void InputEvent(char* Buffer, int Length) override
    {
        // Input event is called when we have received some UTF-8 text,
        // for example CTRL+V will run this event if it got any text,
        // key input will also receive this event
        TH_INFO("[MyApp] got input:\n\t%.*s", (size_t)Length, Buffer);
    }
    void WheelEvent(int X, int Y, bool Horizontal) override
    {
        // Wheel event will be called when cursor was scrolled
        // up/down or right/left, Horizontal indicates direction,
        // X/Y are the scrolling offset
        TH_INFO("[MyApp] scrolled for %i, %i", X, Y);
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        // Here we receive any event related to window activity,
        // you can switch NewState and do different actions based
        // on this value, also you will get X/Y that will be populated
        // with current mouse position if it has changed.
        switch (NewState)
        {
            // Window was resized
            case WindowState_Resize:
                // Tell renderer to resize internal buffers
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);
				
                // Do same actions on a scene if any
                if (Scene != nullptr)
                    Scene->ResizeBuffers();
                break;
            // We have received a close event
            case WindowState_Close:
                // So here we are setting up a message box, we can have only
                // one at a time.
                Activity->Message.Setup(AlertType_Warning, "MyApp", "Do you want to exit?");
                // Add a No button that will act as not confirmed, with ID 1
                Activity->Message.Button(AlertConfirm_Escape, "No", 1);
                // Add a Yes button that will act as confirmed, with ID 2
                Activity->Message.Button(AlertConfirm_Return, "Yes", 2);
                // This operation is async so we have to provide a callback
                // that will be called when result is received, we will get
                // a button id, one from specified
                Activity->Message.Result([this](int Button)
                {
                    // if Yes button was selected we will close the app
                    if (Button == 2)
                        Restate(ApplicationState_Terminated);
                });
                break;
            default:
                // Do nothing
                break;
        }
    }
};

int main()
{
    // Before doing any actions with Tomahawk, initialize it
    // with this function, it will initialize all singletons,
    // sublibraries, static properties and other related stuff,
    // also you can specify what exactly you want it to init by
    // applying TInit mask. Second parameter will specify how
    // exactly you want memory to behave. TMem_Heap will tell
    // the engine to use default malloc/realloc/free functions,
    // value other than zero specifies how much memory will internal
    // mempool have. For example you can set it to TMem_1MB, this way
    // you will get fast memory allocations/deallocations, but strictly
    // limited to 1 MB.
    Tomahawk::Initialize(Tomahawk::TInit_All, Tomahawk::TMem_Heap);
    
    // So here we specify how our app will work and what it should
    // initialize for us.
    Application::Desc Interface;
    // Use D3D11 as a rendering backend, at the moment
    // OGL is not available, at least you shouldn't use it
    Interface.GraphicsDevice.Backend = RenderBackend_D3D11;
    // Center the window
    Interface.Activity.Centered = true;
    // Set window width
    Interface.Activity.Width = 600;
    // Set window height
    Interface.Activity.Height = 450;
    // Use one single-threaded model
    Interface.Threading = EventWorkflow_Singlethreaded;
    // Search for resources in content directory that should be
    // located around executable
    Interface.Directory = "content";
    // How much thread workers do we want
    Interface.TaskWorkersCount = 0;
    // How much event processing units do we want
    Interface.EventWorkersCount = 0;
    // Frame rate lock, zero means no lock
    Interface.FrameLimit = 0;
    // Delta time range max, delta time uses
    // min and max limits to identify how much
    // it should change from 1. in this case, if we run at 60 fps
    // delta time will be 1.0, if we got 120 fps,
    // delta will go to 0.5 and so on
    Interface.MaxFrames = 60;
    // Delta time range min
    Interface.MinFrames = 10;
    // Specify what modules do you want not to be nullptr
    Interface.Usage =
        ApplicationUse_Graphics_Module | // Initialize renderer API
        ApplicationUse_Activity_Module | // Initialize activity (window)
        // ApplicationUse_Audio_Module | // Initialize audio device
        // ApplicationUse_AngelScript_Module | // Initialize VM
        ApplicationUse_Content_Module; // Initialize content manager
    // Disable cursor rendering
    Interface.DisableCursor = false;
    // Enable shader caching system
    Interface.EnableShaderCache = true;

    // Create a new instance of MyApp and tell it
    // to initialize with out Desc
    auto* App = new MyApp(&Interface);
    // Basic init done, now we will run the main loop
    // and start queued jobs
    App->Run(&Interface);
    // As soon as we get Restate(ApplicationState_Terminated)
    // we will get here, so we will release our resources
    App->Release();
    
    // At this stage we are dead, so we are just releasing static stuff
    // that Tomahawk allocated at Initialize function. Note: Assimp will
    // have some static memory that we can't release, it's a developer
    // decision as i think, at least on Windows.
    Tomahawk::Uninitialize();

    return 0;
}
```