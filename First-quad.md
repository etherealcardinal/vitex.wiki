# Requirements

+ **D3D11**
+ **OpenGL**
+ **SDL2**

# Let's make first quad!

This program will show how to create a simple quad using immediate mode rendering:
```cpp
#include <tomahawk/tomahawk.h>
#include <tomahawk/core/engine.h>

using namespace Tomahawk::Core;
using namespace Tomahawk::Compute;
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
    void Initialize() override
    {
    }
    void Dispatch(Timer* Time) override
    {
        // Check if Escape was pressed to stop
        // the application
        if (Activity->IsKeyDownHit(KeyCode::ESCAPE))
            Stop();
    }
    void Publish(Timer* Time) override
    {
        // OpenGL wants inverted Y in this case, result may
        // differ between OpenGL and D3D because it is a simple
        // immediate renderer that doesn't do any coodinate system
        // adjustments
        float M = (TH_LEFT_HANDED ? 1.0f : -1.0f);
        // Calculate some positions to animate the
        // resulting quad because why not
        float T = (float)Time->GetElapsed() * 0.001f;
        float X = sin(T), Y = cos(T), Z = sin(T / 2.0f);

        // Set output window as render target
        Renderer->SetTarget();
        // Clear background color to black
        Renderer->Clear(0.0f, 0.0f, 0.0f);
        // Clear depth buffer
        Renderer->ClearDepth();
        // Begin immediate mode rendering,
        // you can have more than one Begin/End,
        // under the hood they are using modern
        // API, so it's relatively cheap to use them
        Renderer->ImBegin();
        {
            // Set transformation matrix to
            // change quad's position without
            // directly affecting vertices,
            // in this case, we set translation
            // to X, Y, 0, scale to 0.5, 0.5, 0.5
            // and rotation Z to Z.
            Renderer->ImTransform(
                Matrix4x4::CreateTranslation(Vector3(X, Y)) *
                Matrix4x4::CreateScale(0.5) *
                Matrix4x4::CreateRotationZ(Z));

            // Emit a vertex, this system doesn't
            // use indices, so we have to make 6
            // vertices instead of 4
            Renderer->ImEmit();
            // Set position
            Renderer->ImPosition(-0.5, -0.5f * M, 0);
            // Set texcoord
            Renderer->ImTexCoord(0.0, 0.0);
            // Set color
            Renderer->ImColor(0, 1, 1, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(-0.5, 0.5f * M, 0);
            Renderer->ImTexCoord(0.0, 1.0);
            Renderer->ImColor(1, 0, 1, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(0.5, 0.5f * M, 0);
            Renderer->ImTexCoord(1.0, 1.0);
            Renderer->ImColor(1, 1, 0, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(0.5, -0.5f * M, 0);
            Renderer->ImTexCoord(1.0, 0.0);
            Renderer->ImColor(1, 1, 0, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(-0.5, -0.5f * M, 0);
            Renderer->ImTexCoord(0.0, 0.0);
            Renderer->ImColor(0, 1, 1, 1);

            // Emit next vertex ...
            Renderer->ImEmit();
            Renderer->ImPosition(0.5, 0.5f * M, 0);
            Renderer->ImTexCoord(1.0, 1.0);
            Renderer->ImColor(1, 1, 0, 1);
        }
        // We have built our mesh, it's
        // time to draw it. It can be made
        // with End function
        Renderer->ImEnd();

        // Submit commands to GPU
        Renderer->Submit();
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        switch (NewState)
        {
            case WindowState::Resize:
                // Resize buffers to keep up with window
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);
                break;
            case WindowState::Close:
                // Close app at first request
                Stop();
                break;
        }
    }
};

int main()
{
    // Init
    Tomahawk::Initialize((uint32_t)Tomahawk::Preset::Game);
    {
        Application::Desc Init;
        // Disable VSync to see how it goes
        Init.GraphicsDevice.VSyncMode = VSync::Off;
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
        App->Start();
        App->Release();
    }
    // Deinit
    Tomahawk::Uninitialize();

    return 0;
}
```