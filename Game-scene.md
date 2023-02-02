# Requirements

+ **D3D11**
+ **OpenGL**
+ **OpenSSL**
+ **SDL2**

# A simple game scene

Scene will have a textured non-movable floor, textured cube with physics that will fall on top of the floor, sun light with shadows and sky dome. By pressing \<E\> you can clone the original movable cube at camera's position and apply velocity on it, by pressing \<Q\> you can switch between zero gravity and normal gravity. Camera will have only two renderers: model renderer and light renderer. Application itself will be multithreaded, beware of that.

This program will show how to create a simple game scene:
```cpp
#include <tomahawk/tomahawk.h>
#include <tomahawk/engine/components.h> // Will add components module (built-in components)
#include <tomahawk/engine/renderers.h> // Will add renderers module (built-in renderers)

using namespace Tomahawk::Core;
using namespace Tomahawk::Compute;
using namespace Tomahawk::Engine;
using namespace Tomahawk::Graphics;
using namespace Tomahawk::Script;

class MyGame : public Application
{
public:
    explicit MyGame(Application::Desc* Conf) : Application(Conf)
    {
    }
    virtual ~MyGame() override = default;
    void Initialize() override
    {
        Promise<Texture2D*> Diffuse = Content->LoadAsync<Texture2D>("https://img.freepik.com/free-vector/simple-pattern-background_1319-147.jpg"); // Try to load a 2D texture from web server
        Model* Cube = Content->Load<Model>("cube.xml"); // Try to load a model object from ./content/cube.xml

        if (!Cube)
            return Stop(1); // Exit with code 0x1 if there is no model to show

        SceneGraph::Desc Init = SceneGraph::Desc::Get(this); // Generate a scene desc from application (fill pointers)
        Init.Simulator.WaterNormal = Vector3::Zero(); // Physics simulator water normal
        Init.Simulator.Gravity = Vector3(0, -10.0f, 0); // Physics simulator gravity force and direction
        Init.Simulator.AirDensity = 1.2f; // Physics simulator air density
        Init.Simulator.WaterDensity = 0.0f; // Physics simulator water density
        Init.Simulator.WaterOffset = 0.0f; // Physics simulator water offset
        Init.Simulator.MaxDisplacement = 1000; // Physics simulator water displacement
        Init.Simulator.EnableSoftBody = false; // Physics simulator activate soft bodies
        Init.StartMaterials = 128; // Initial materials buffer size
        Init.StartEntities = 256; // Initial entities buffer size
        Init.StartComponents = 512; // Initial components buffer size (per component type)
        Init.GrowMargin = 128; // Material/entity/component buffer grow margin (if buffer does not have at least GM elements, it will be resized)
        Init.MaxUpdates = 256; // Max updates per tick for component indexing
        Init.PointsSize = 256; // Point light shadow map size (per cubemap face)
        Init.PointsMax = 4; // Max shadowed point lights visible on screen
        Init.SpotsSize = 512; // Spot light shadow map size
        Init.SpotsMax = 8; // Max shadowed spot lights visible on screen
        Init.LinesSize = 1024; // Line light shadow map size
        Init.LinesMax = 2; // Max shadowed line lights visible on screen
        Init.VoxelsSize = 128; // Voxel buffer map size (3D)
        Init.VoxelsMax = 4; // Max GI volumes visible on screen
        Init.GrowRate = 0.25f; // Material/entity/component buffer grow rate (percent)
        Init.RenderQuality = 1.0f; // Render quality of output buffers
        Init.EnableHDR = false; // Use HDR rendering
        Init.Mutations = true; // Allow event listeners and material/entity/component mutation callbacks

        Scene = new SceneGraph(Init); // Create a new scene using desc
        Simulator* Physics = Scene->GetSimulator(); // Get a simulator reference

        Material* FloorMaterial = Scene->AddMaterial(); // Add a material for this floor
        FloorMaterial->Surface.Diffuse = 0.75f; // Make material's diffuse color a bit darker
        FloorMaterial->SetName("floor-material"); // Set material name

        Material* TopMaterial = Scene->AddMaterial();
        TopMaterial->SetName("top-material");

        // Await for external image to load (will be called only if image has managed to load while application was initializing or active)
        Diffuse.Await([FloorMaterial, TopMaterial](Texture2D*&& Diffuse)
        {
            FloorMaterial->SetDiffuseMap(Diffuse); // Set a diffuse texture
            TopMaterial->SetDiffuseMap(Diffuse);
        });

        Entity* Floor = Scene->AddEntity(); // Add a new entity that will represent a floor
        {
            auto* Where = Floor->GetTransform();
            Where->SetPosition(Vector3(0.0f, -2.0f, 0.0f)); // Set XYZ position
            Where->SetScale(Vector3(50.0f, 1.0f, 50.0f)); // Set XYZ scale

            auto* Drawable = Floor->AddComponent<Components::Model>(); // Add a model component
            Drawable->TexCoord = Vector2(-100.0f, 100.0f); // Set a texture scaling to map on object properly (negate X because original model has incorrect X texcoord)
            Drawable->SetDrawable(Cube); // Set a model that should be drawn
            Drawable->SetMaterialAll(FloorMaterial); // Set floor material for each mesh of a model (if drawable is null or material is null then nothing will be drawn)

            auto* Body = Floor->AddComponent<Components::RigidBody>(); // Add a physics component of rigid body
            Body->Load(Physics->CreateCube(), 0.0f); // Add a cube collision shape and set a zero mass (static body)
        }
        Floor->SetName("floor");

        Entity* Top = Scene->AddEntity(); // Add a new entity that will represent a cube on top of the floor
        {
            auto* Where = Top->GetTransform();
            Where->SetPosition(Vector3(0.0f, 10.0f, 0.0f));

            auto* Drawable = Top->AddComponent<Components::Model>();
            Drawable->TexCoord = Vector2(-4.0f, 4.0f);
            Drawable->SetDrawable(Cube);
            Drawable->SetMaterialAll(TopMaterial);

            auto* Body = Top->AddComponent<Components::RigidBody>();
            Body->Load(Physics->CreateCube(), 100.0f); // Add a cube collision shape and set a non-zero mass so it won't be static
        }
        Top->SetName("top");

        Entity* Light = Scene->AddEntity(); // Add a new entity that will represent a sun
        {
            auto* Where = Light->GetTransform();
            Where->SetPosition(Vector3(-10.0f, 10.0f, -10.0f)); // Position is direction

            auto* Line = Light->AddComponent<Components::LineLight>();
            Line->Shadow.Enabled = true; // Enable shadows
            Line->Shadow.Softness = 6.0f; // Set softness
            Line->Shadow.Iterations = 64; // PCF iterations for soft shadows
            Line->Shadow.Bias = 0.00007f; // Shadow bias
            Line->Sky.Intensity = 12.0f; // Sky dome intensity
            Line->Emission = 4.0f; // Light intensity
        }
        Light->SetName("light");

        Entity* Camera = Scene->GetCameraEntity(); // Get camera entity (will return current camera or add a new entity with camera component)
        {
            auto* Where = Camera->GetTransform();
            Where->SetRotation(Vector3(Mathf::Deg2Rad() * 30.0f, 0.0f, 0.0f)); // Rotate down 30 degrees
            Where->SetPosition(Vector3(0.0f, 5.0f, -10.0f)); // Move back and up

            Camera->AddComponent<Components::FreeLook>(); // Add a component to rotate an entity based on cursor position
            Camera->AddComponent<Components::Fly>(); // Add a component to move an entity based on keyboard inputs
        }
        Camera->SetName("camera");

        auto* System = Scene->GetRenderer(); // Get current render system (will be returned from current camera)
        System->AddRenderer<Renderers::Model>(); // Add a model renderer to display models
        System->AddRenderer<Renderers::Lighting>(); // Add a lighting renderer to display: probe, point, spot, line, ambient lights and GI volumes
    }
    void Dispatch(Timer* Time) override
    {
        if (Activity->IsKeyDownHit(KeyCode::E)) // Copy an entity with name <top> and place it randomly when key E was pressed and then released
        {
            auto Entities = Scene->QueryByName("top"); // Fetch all entities matching that name
            if (!Entities.empty())
            {
                Entity* Copy = Scene->CloneEntity(Entities.front()); // Get first entity and perform a clone operation
                auto* Camera = Scene->GetCameraEntity();
                auto* Where = Camera->GetTransform();
                Copy->GetTransform()->SetPosition(Where->GetPosition()); // Move copied entity to current camera position
                Copy->SetName("top-copy"); // Change the name of a copy to something else to avoid querying it next time

                auto* Body = Copy->GetComponent<Components::RigidBody>(); // Get a rigid body component
                if (Body != nullptr) // Check just in case it does not exist
                {
                    Body->SetTransform(true); // Synchronize rigid body kinematically (non-physically affected maner in this case)
                    Body->GetBody()->SetLinearVelocity(Where->Forward() * 20.0f); // Accelerate body, set linear velocity to camera's forward vector (normal) multiplied by 20 units
                }
            }
        }
        else if (Activity->IsKeyDownHit(KeyCode::Q)) // Switch gravity between zero and default when key Q was pressed and then released
        {
            auto* Simulator = Scene->GetSimulator(); // Fetch a physics engine reference
            Simulator->SetGravity(Simulator->GetGravity().Y < 0.0f ? Vector3::Zero() : Scene->GetConf().Simulator.Gravity); // If last gravity was non-zero set to zero otherwise set to default from scene config
        }

        Scene->Dispatch(Time); // Perform synchronization if needed, dispatch events, transactions and gameplay logic (should be called from main thread)
    }
    void Publish(Timer* Time) override
    {
        Renderer->Clear(0, 0, 0);
        Renderer->ClearDepth();

        Scene->Publish(Time); // Enqueue rendering commands to GPU to draw to internal scene image buffer
        Scene->Submit(); // Draw a quad with internal scene image buffer

        Renderer->Submit();
    }
    void WindowEvent(WindowState NewState, int X, int Y) override
    {
        switch (NewState)
        {
            case WindowState::Resize:
                Renderer->ResizeBuffers((unsigned int)X, (unsigned int)Y);
                if (Scene != nullptr) // Can be called before initialization or after scene destruction
                    Scene->ResizeBuffers(); // Resize all dynamic scene buffers as well as camera-only buffers
                break;
            case WindowState::Close:
                Activity->Message.Setup(AlertType::Warning, "My Game", "Do you want to exit the demo scene?"); // Show a popup to determine if we need to exit
                Activity->Message.Button(AlertConfirm::Escape, "No", 1); // Add cancel button with id #1
                Activity->Message.Button(AlertConfirm::Return, "Yes", 2); // Add accept button with id #2
                Activity->Message.Result([this](int Button)
                {
                    if (Button == 2) // If button pressed was with id #2 (Yes) then exit
                    Stop(); // Exit with code 0x0
                }); // Await for results (non-blocking)
                break;
            default:
                break;
        }
    }
};

int main()
{
    Application::Desc Init;
    Init.GraphicsDevice.VSyncMode = VSync::On; // Enable VSync level 1 which will also lock the framerate to a maximum refreshrate of current monitor (higher level = less framerate)
    Init.Activity.FreePosition = true;
    Init.Activity.Maximized = true;
    Init.Activity.Title = "Demo";
    Init.Environment = "content"; // Directory to load content from

    Tomahawk::Initialize((uint32_t)Tomahawk::Preset::Game);
    int ExitCode = Application::StartApp<MyGame>(&Init); // Easier way to start an app (will create and destroy), also returns exit code that can be used
    Tomahawk::Uninitialize();

    return ExitCode;
}
```

# Assets

Image will be downloaded from the internet or won't be shown. You will have to create a ./content folder near executable file with one file:
+ **cube.xml** (required)


cube.xml:
```xml
<model>
    <options i="4169419" />
    <max x="1.000000" y="1.000000" z="1.000000" w="1.000000" />
    <min x="-1.000000" y="-1.000000" z="-1.000000" w="-1.000000" />
    <meshes>
        <mesh>
            <name s="Cube" />
            <world m11="1.000000" m12="0.000000" m13="0.000000" m14="0.000000" m21="0.000000" m22="0.000000" m23="-1.000000" m24="0.000000" m31="0.000000" m32="1.000000" m33="0.000000" m34="0.000000" m41="0.000000" m42="0.000000" m43="0.000000" m44="1.000000" />
            <vertices>
                <iv-array>-1 1 1 0.875 -0.5 0 0 1 -1 0 0 0 1 0 -1 -1 -1 -1 0 0 0 0 1 -1 1 0.625 -0.75 0 0 1 -1 0 0 0 1 0 -1 -1 -1 -1 0 0 0 0 1 1 1 0.625 -0.5 0 0 1 -1 0 0 0 1 0 -1 -1 -1 -1 0 0 0 0 1 -1 1 0.625 -0.75 0 -1 0 0 0 1 1 0 0 -1 -1 -1 -1 0 0 0 0 -1 -1 -1 0.375 -1 0 -1 0 0 0 1 1 0 0 -1 -1 -1 -1 0 0 0 0 1 -1 -1 0.375 -0.75 0 -1 0 0 0 1 1 0 0 -1 -1 -1 -1 0 0 0 0 -1 -1 1 0.625 -0 -1 0 0 0 0 1 0 -1 0 -1 -1 -1 -1 0 0 0 0 -1 1 -1 0.375 -0.25 -1 0 0 0 0 1 0 -1 0 -1 -1 -1 -1 0 0 0 0 -1 -1 -1 0.375 -0 -1 0 0 0 0 1 0 -1 0 -1 -1 -1 -1 0 0 0 0 1 1 -1 0.375 -0.5 0 0 -1 1 0 0 0 1 0 -1 -1 -1 -1 0 0 0 0 -1 -1 -1 0.125 -0.75 0 0 -1 1 0 0 0 1 0 -1 -1 -1 -1 0 0 0 0 -1 1 -1 0.125 -0.5 0 0 -1 1 0 0 0 1 0 -1 -1 -1 -1 0 0 0 0 1 1 1 0.625 -0.5 1 0 0 0 0 1 0 1 0 -1 -1 -1 -1 0 0 0 0 1 -1 -1 0.375 -0.75 1 0 0 0 0 1 0 1 0 -1 -1 -1 -1 0 0 0 0 1 1 -1 0.375 -0.5 1 0 0 0 0 1 0 1 0 -1 -1 -1 -1 0 0 0 0 -1 1 1 0.625 -0.25 0 1 0 0 0 1 -1 0 0 -1 -1 -1 -1 0 0 0 0 1 1 -1 0.375 -0.5 0 1 0 0 0 1 -1 0 0 -1 -1 -1 -1 0 0 0 0 -1 1 -1 0.375 -0.25 0 1 0 0 0 1 -1 0 0 -1 -1 -1 -1 0 0 0 0 -1 -1 1 0.875 -0.75 0 0 1 -1 0 0 0 1 0 -1 -1 -1 -1 0 0 0 0 -1 -1 1 0.625 -1 0 -1 0 0 0 1 1 0 0 -1 -1 -1 -1 0 0 0 0 -1 1 1 0.625 -0.25 -1 0 0 0 0 1 0 -1 0 -1 -1 -1 -1 0 0 0 0 1 -1 -1 0.375 -0.75 0 0 -1 1 0 0 0 1 0 -1 -1 -1 -1 0 0 0 0 1 -1 1 0.625 -0.75 1 0 0 0 0 1 0 1 0 -1 -1 -1 -1 0 0 0 0 1 1 1 0.625 -0.5 0 1 0 0 0 1 -1 0 0 -1 -1 -1 -1 0 0 0 0</iv-array>
                <size>24</size>
            </vertices>
            <indices>
                <i-array>0 1 2 0 18 1 3 4 5 3 19 4 6 7 8 6 20 7 9 10 11 9 21 10 12 13 14 12 22 13 15 16 17 15 23 16</i-array>
                <size>36</size>
            </indices>
        </mesh>
    </meshes>
</model>
```
