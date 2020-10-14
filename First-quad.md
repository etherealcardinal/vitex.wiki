# Requirements

+ **D3D11**
+ **OpenGL**
+ **SDL2**

# Let's make first quad!

This program will show how to create a simple quad using immediate mode rendering:
```cpp
// This header file automatically includes everything
#include <tomahawk/tomahawk.h>

// Just to for simplicity
using namespace Tomahawk::Rest;
using namespace Tomahawk::Engine;
using namespace Tomahawk::Graphics;

// Application basis
class MyApp : public Application
{
public:
    MyApp(Application::Desc* Conf) : Application(Conf)
    {
        // No need for extra initialization
    }
    void Render(Timer* Time) override
    {
        // Clear background color to black
        Renderer->Clear(0.0f, 0.0f, 0.0f);
        // Clear depth buffer
        Renderer->ClearDepth();
        // Begin immediate mode rendering,
        // you can have more than one Begin/End,
        // under the hood they are using modern
        // API, so it's relatively cheap to use them
        Renderer->Begin();
        {
            // Emit a vertex, this system doesn't
            // use indices, so we have to make 6
            // vertices instead of 4
            Renderer->Emit();
            // Set position
            Renderer->Position(-0.5, -0.5, 0);
            // Set texcoord
            Renderer->TexCoord(0.0, 0.0);
            // Set color
            Renderer->Color(0, 1, 1, 1);

            // Emit next vertex ...
            Renderer->Emit();
            Renderer->Position(-0.5, 0.5, 0);
            Renderer->TexCoord(0.0, 1.0);
            Renderer->Color(1, 0, 1, 1);

            // Emit next vertex ...
            Renderer->Emit();
            Renderer->Position(0.5, 0.5, 0);
            Renderer->TexCoord(1.0, 1.0);
            Renderer->Color(1, 1, 0, 1);

            // Emit next vertex ...
            Renderer->Emit();
            Renderer->Position(0.5, -0.5, 0);
            Renderer->TexCoord(1.0, 0.0);
            Renderer->Color(1, 1, 0, 1);

            // Emit next vertex ...
            Renderer->Emit();
            Renderer->Position(-0.5, -0.5, 0);
            Renderer->TexCoord(0.0, 0.0);
            Renderer->Color(0, 1, 1, 1);

            // Emit next vertex ...
            Renderer->Emit();
            Renderer->Position(0.5, 0.5, 0);
            Renderer->TexCoord(1.0, 1.0);
            Renderer->Color(1, 1, 0, 1);
        }
        // We have built our mesh, it's
        // time to draw it. It can be made
        // with End function
        Renderer->End();
        // Submit commands to GPU
        Renderer->Submit();
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        switch (NewState)
        {
            case WindowState_Resize:
                // Resize buffers to keep up with window
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);
                break;
            case WindowState_Close:
                // Close app at first request
                Restate(ApplicationState_Terminated);
                break;
        }
    }
};

int main()
{
    // Init
    Tomahawk::Initialize();
    {
        Application::Desc Init;
        // Disable VSync to see how it goes
        Init.GraphicsDevice.VSyncMode = VSync_Disabled;
        // Use D3D11 as backend API
        Init.GraphicsDevice.Backend = RenderBackend_D3D11;
        // Window width is 500
        Init.Activity.Width = 500;
        // Window height is 500
        Init.Activity.Height = 500;
        // Window will be spawned at the
        // center of the screen
        Init.Activity.Centered = true;
        // Set some title
        Init.Activity.Title = "My App";

        // Run...
        Application* App = new MyApp(&Init);
        App->Run(&Init);
        App->Release();
    }
    // Deinit
    Tomahawk::Uninitialize();

    return 0;
}
```