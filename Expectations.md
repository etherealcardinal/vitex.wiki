# Requirements

None

# Example

This program shows how to use expectations API:

```cpp
#include <vitex/vitex.h>

using namespace Vitex::Core;

int main()
{
    Vitex::Runtime Scope;
    {
        auto Num1 = FromString<int32_t>("1"); // Returns IO expects<>
        if (Num1)
            printf("num (1): %i\n", *Num1); // Unwrapping value will cause panic if no value is stored
        else
            printf("num (1): %s\n", Num1.What().c_str()); // What is a helper function to print error text

        int32_t Num2 = *FromString<int32_t>("2"); // Unwrapping rvalue in-place
        printf("num (2): %i\n", Num2);

        int32_t Num3 = FromString<int32_t>("3").Expect("parsing int32"); // Rust-like expect()
        printf("num (3): %i\n", Num3);

        int32_t Num4 = FromString<int32_t>("4").Or(0); // Get stored value or other value
        printf("num (4): %i\n", Num4);

        auto Num5 = FromString<int32_t>("invalid"); // Will store failure
        if (Num5)
            printf("num (5): %i\n", *Num5);
        else
            printf("num (5): %s\n", Num5.What().c_str());

        printf("num (5): errno %i", Num5.Error().value());
        (void)getchar();
    }
    return 0;
}
```