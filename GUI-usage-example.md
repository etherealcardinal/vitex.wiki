# Requirements

+ **D3D11**
+ **OpenGL**
+ **OpenSSL**
+ **SDL2**

# GUI example

Embedded GUI library allows HTML and CSS usage, as well as MVC bindings, also there is support for AngelScript scripts. This example is pretty basic, here we are loading font, then injecting some CSS to \<head\>, then injecting some HTML to \<body\>. Twice a second we update FPS and frame time metrics.

This program will show how to create a simple GUI:
```cpp
#include <tomahawk/tomahawk.h>
#include <tomahawk/core/engine.h>
#include <tomahawk/engine/renderers.h>

using namespace Tomahawk::Core;
using namespace Tomahawk::Compute;
using namespace Tomahawk::Engine;
using namespace Tomahawk::Graphics;

class MyGame : public Application
{
public:
    explicit MyGame(Application::Desc* Conf) : Application(Conf)
    {
    }
    virtual ~MyGame() override = default;
    void Initialize() override
    {
        Scene = new SceneGraph(SceneGraph::Desc::Get(this)); // Create a new scene with default config
        Entity* Camera = Scene->GetCameraEntity(); // Create and apply a new camera
        RenderSystem* System = Scene->GetRenderer(); // Fetch camera's renderer
        auto* UI = System->AddRenderer<Renderers::UserInterface>()->GetContext(); // Add UI renderer and fetch it's context

        UI->LoadFontFace("https://fonts.gstatic.com/s/audiowide/v16/l7gdbjpo0cum0ckerWCdlg_O.woff2"); // Try to load a font-face from remote URL (there is no embedded font so it must be present in order to render any text)
        UI->AddCSS(TH_STRINGIFY(
            .quad {
                width: 100%;
                height: 100%;
                display: flex;
                justify-content: center;
                align-items: center;
            }
            .metrics {
                font-family: "Audiowide";
                font-size: 16px;
                position: absolute;
                top: 6px;
                left: 6px;
                padding: 6px 8px;
                border: 1px #333;
                border-radius: 6px;
                width: 160px;
                display: block;
                background-color: #101010;
            }
            body {
                position: relative;
            }
            p {
                display: block;
                color: #32a852;
            }
            span {
                color: #fafafa;
            }
            quad {
                background-color: yellow;
                width: 200px;
                height: 200px;
                animation: 6s linear infinite alternate quad-animation;
            }
            @keyframes quad-animation {
                from { }
                to { transform: rotateZ(360deg); }
            })); // Create a new DOM and apply this CSS on it (returns updated DOM); will add <style> tag to <head>; you can also load a CSS file which will add <link> to <head>
        UI->EvalHTML(TH_STRINGIFY(
            <div class="quad">
                <quad></quad>
            </div>
            <div class="metrics"></div>
        )).Show(); // Apply this HTML to current DOM and show it (returns updated DOM); will replace <body> inner HTML with provided value
    }
    void Dispatch(Timer* Time) override
    {
        static double Timeout = 0.0; // Save last time we updated the GUI
        if (Time->GetElapsedMills() - Timeout > 500.0) // If last time we updated the GUI was later than 500 ms then perform update
        {
            std::string HTML = Form(
                "<p>%i <span>fps</span></p>"
                "<p>%f <span>ms</span></p>",
                (int)Time->GetFrames(),
                Time->GetStep() * 1000.0).R(); // Generate two text elements with FPS and frame time

            GetGUI()->ReplaceHTML(".metrics", HTML); // Fetch current GUI context and replace inner HTML of element that is matching ".metrics" selector
            Timeout = Time->GetElapsedMills(); // Save last updated time
        }

        Scene->Dispatch(Time);
    }
    void Publish(Timer* Time) override
    {
        Renderer->Clear(0, 0, 0);
        Renderer->ClearDepth();

        Scene->Publish(Time);
        Scene->Submit();

        Renderer->Submit();
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        switch (NewState)
        {
            case WindowState::Resize:
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);
                if (Scene != nullptr)
                    Scene->ResizeBuffers();
                break;
            case WindowState::Close:
                Stop();
                break;
            default:
                break;
        }
    }
};

int main()
{
    Application::Desc Init;
    Init.GraphicsDevice.VSyncMode = VSync::Off;
    Init.Activity.FreePosition = true;
    Init.Activity.Maximized = true;
    Init.Activity.Title = "Demo";

    Tomahawk::Initialize((uint32_t)Tomahawk::Preset::Game);
    int ExitCode = Application::StartApp<MyGame>(&Init);
    Tomahawk::Uninitialize();

    return ExitCode;
}
```
