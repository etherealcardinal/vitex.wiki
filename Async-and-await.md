# Requirements

+ **OpenSSL**

# Async/await example

This program shows how to make a async/await based app:

```cpp
#include <tomahawk/tomahawk.h>

using namespace Tomahawk::Core;
using namespace Tomahawk::Compute;

Async<std::string> GetHash()
{
    // Create async object that returns std::string
    Async<std::string> Result;
    
    // Set timeout of 40 ms to current scheduler
    Schedule::Get()->SetTimeout(40, [Result]() mutable
    {
        // Random chance of error
        bool IsError = (Mathf::Select(0, 10) > 5);
        if (!IsError)
        {
            // If we are ok then return random MD5 hash
            Result = Common::MD5Hash(Common::RandomBytes(8));
        }
        else
        {
            // If we got error then return empty string
            Result = "";
        }
    });
    
    // Return async object that will
    // be resolved in approx 40 ms
    return Result;
}
Async<bool> SetHash(const std::string& Value)
{
    // Create async object that returns bool
    Async<bool> Result;
    
    // Set timeout of 100 ms to current scheduler because writes are
    // often longer than reads
    Schedule::Get()->SetTimeout(100, [Result, Value]() mutable
    {
        // Random chance of error
        bool IsError = (Mathf::Select(0, 10) > 5);
        
        // Set result of async object
        Result = IsError;
    });
    
    // Return async object that will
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
        Policy.Async = false;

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
                bool Result = Coawait(SetHash(Common::MD5Hash(Hash)));
                
                // If we got error then we return -2
                if (!Result)
                    return -2;
                
                // Else 0
                return 0;
            }).Await([Debug](int Code)
            {
                // Log result based on returned code
                if (Code == -1)
                    Debug->WriteLine("hash-get-err");
                else if (Code == -2)
                    Debug->WriteLine("hash-set-err");
                else
                    Debug->WriteLine("hash-set");
            });
        }
        
        // Start coasync/coawait testing
        Debug->WriteLine("test-start");
        
        // Process incoming tasks while there
        // are any
        while (Queue->Dispatch());
        
        // End testing
        Debug->WriteLine("test-end");
        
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