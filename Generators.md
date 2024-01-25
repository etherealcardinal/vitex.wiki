# Requirements

None

# Example

This program shows how to use C++20-like generators:

```cpp

#include <vitex/vitex.h>
#include <iostream>

using namespace Vitex::Core;

/*
    This is basically a C++20 example code rewritten for Vitex generators
    https://en.cppreference.com/w/cpp/language/coroutines#co_yield
*/
Generator<uint64_t> FibonacciSequence(uint8_t Size)
{
    /* Return a coroutine wrapped into a generator */
    return Cogenerate<uint64_t>([Size](Generator<uint64_t>& Results) -> Promise<void>
    {
        if (Size == 0)
            CoreturnVoid;

        /*
            This is equal to:
                co_yield 0;
        */
        Coawait(Results << 0);
        if (Size == 1)
            CoreturnVoid;

        Coawait(Results << 1);
        if (Size == 2)
            CoreturnVoid;

        uint64_t A = 0, B = 1;
        for (uint8_t i = 2; i < Size; i++)
        {
            uint64_t C = A + B;
            Coawait(Results << C);
            A = B;
            B = C;
        }

        CoreturnVoid;
    });
}

int main()
{
    Vitex::Runtime Scope;
    Console* Debug = Console::Get();
    Debug->Show();

    /* This example is fully singlethreaded */
    Schedule::Desc Policy;
    Policy.Parallel = false;

    Schedule* Queue = Schedule::Get();
    Queue->Start(Policy);

    Coasync<void>([]() -> Promise<void>
    {
        /*
            Receive a number generator,
            this call won't actually
            execute anything, only prepare
            the generator
        */
        auto Sequence = FibonacciSequence(64);

        /*
            Await for results and if there are
            any then print out received value
        */
        for (size_t j = 0; Coawait(Sequence.Next()); j++)
            std::cout << "fib(" << j << ")=" << Sequence() << '\n';
        CoreturnVoid;
    });

    while (Queue->Dispatch());
    Queue->Release();
    (void)getchar();

    return 0;
}
```