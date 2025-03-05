# Generators
This program shows how to use C++20-like generators:

```cpp
#include <vitex/vitex.h>
#include <iostream>

using namespace vitex::core;

/*
    this is basically a c++20 example code rewritten for vitex generators
    https://en.cppreference.com/w/cpp/language/coroutines#co_yield
*/
generator<uint64_t> fibonacci_sequence(uint8_t size)
{
    /* defer a coroutine wrapped into a generator */
    return cogenerate<uint64_t>([size](generator<uint64_t>& results) -> promise<void>
    {
        if (size == 0)
            coreturn_void;

        /*
            this is equal to:
                co_yield 0;
        */
        coawait(results << 0);
        if (size == 1)
            coreturn_void;

        coawait(results << 1);
        if (size == 2)
            coreturn_void;

        uint64_t a = 0, b = 1;
        for (uint8_t i = 2; i < size; i++)
        {
            uint64_t c = a + b;
            coawait(results << c);
            a = b;
            b = c;
        }

        coreturn_void;
    });
}

int main()
{
    vitex::runtime scope;
    console* debug = console::get();
    debug->show();

    /* this example is fully singlethreaded */
    schedule::desc policy;
    policy.parallel = false;

    schedule* queue = schedule::get();
    queue->start(policy);

    coasync<void>([]() -> promise<void>
    {
        /*
            receive a number generator,
            this call won't actually
            execute anything, only prepare
            the generator
        */
        auto sequence = fibonacci_sequence(93);

        /*
            await for results and if there are
            any then print out received value
        */
        for (size_t j = 0; coawait(sequence.next()); j++)
            std::cout << "fib(" << j << ")=" << sequence() << '\n';
        coreturn_void;
    });

    while (queue->dispatch());
    queue->release();
    (void)getchar();

    return 0;
}
```