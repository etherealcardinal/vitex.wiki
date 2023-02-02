# Requirements

+ **OpenSSL**

# Async/await example

This program shows how to make a async/await based app:

```cpp
#include <tomahawk/tomahawk.h>
#include <tomahawk/core/compute.h> // Will add compute module (cryptographic, trigonometry, physics functions)

using namespace Tomahawk::Core;
using namespace Tomahawk::Compute;

Promise<std::string> GetHash()
{
    // Create a promise object that returns std::string
    Promise<std::string> Result;
    
    // Set timeout of 40 ms to current scheduler
    Schedule::Get()->SetTimeout(40, [Result]() mutable
    {
        // Random chance of error
        bool IsError = (Mathf::Select(0, 10) > 8);
        if (!IsError)
        {
            // If we are ok then return random MD5 hash
            Result = Crypto::Hash(Digests::MD5(), Crypto::RandomBytes(8));
        }
        else
        {
            // If we got error then return empty string
            Result = "";
        }
    });
    
    // Return a promise object that will
    // be resolved in approx 40 ms
    return Result;
}
Promise<bool> SetHash(const std::string& Value)
{
    // Create a promise object that returns bool
    Promise<bool> Result;
    
    // Set timeout of 100 ms to current scheduler because writes are
    // often longer than reads
    Schedule::Get()->SetTimeout(100, [Result, Value]() mutable
    {
        // Random chance of error
        bool IsError = (Mathf::Select(0, 10) > 8);
        
        // Set result of a promise object
        Result = IsError;
    });
    
    // Return a promise object that will
    // be resolved in approx 100 ms
    return Result;
}

int main()
{
    Tomahawk::Initialize((uint32_t)Tomahawk::Preset::App);
    {
        // Show the Console
        Console* Debug = Console::Get();
        Debug->Show();
        
        // Make scheduler work singlethreaded
        Schedule::Desc Policy;
        Policy.Parallel = false;

        // Start scheduler
        Schedule* Queue = Schedule::Get();
        Queue->Start(Policy);
        
        // For example, we run 8 coasync tasks
        // with random results and based on these
        // results we log results
        for (uint32_t i = 0; i < 8; i++)
        {
            // Start coasync task, it can be started
            // only when we have a working scheduler,
            // here we use Coasync<T> that returns
            // Async<T>, there is a non template version
            // that can be used when we don't need to
            // work with result of this coasync
            Coasync<int>([]()
            {
                // Try receive and coawait hash
                std::string Hash = Coawait(GetHash());
                
                // If we got error then we return -1
                if (Hash.empty())
                    return -1;
                
                // Try set and coawait hash
                bool Result = Coawait(SetHash(Crypto::Hash(Digests::MD5(), Hash)));
                
                // If we got error then we return -2
                if (!Result)
                    return -2;
                
                // Else 0
                return 0;
            }).Await([Debug](int Code)
            {
                // Log result based on returned code
                if (Code == -1)
                    Debug->WriteLine("cannot fetch hash");
                else if (Code == -2)
                    Debug->WriteLine("cannot update hash");
                else
                    Debug->WriteLine("updated hash");
            });
        }
        
        // Start coasync/coawait testing
        Debug->WriteLine("test start");
        
        // Process incoming tasks while there
        // are any
        while (Queue->Dispatch());
        
        // End testing
        Debug->WriteLine("test end");
        
        // Hold execution
        Debug->Read(1);
        
        // Release memory
        Queue->Release();
        Debug->Release();
    }
    Tomahawk::Uninitialize();

    return 0;
}
```