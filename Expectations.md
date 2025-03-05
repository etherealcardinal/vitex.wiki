# Example
This program shows how to use expectations API:

```cpp
#include <vitex/vitex.h>

using namespace vitex::core;

int main()
{
    vitex::runtime scope;
    {
        auto num1 = from_string<int32_t>("1"); // returns IO expects<>
        if (num1)
            printf("num (1): %i\n", *num1); // unwrapping value will cause panic if no value is stored
        else
            printf("num (1): %s\n", num1.what().c_str()); // what is a helper function to print error text

        int32_t num2 = *from_string<int32_t>("2"); // unwrapping rvalue in-place
        printf("num (2): %i\n", num2);

        int32_t num3 = from_string<int32_t>("3").expect("int32 parsing error"); // rust-like expect()
        printf("num (3): %i\n", num3);

        int32_t num4 = from_string<int32_t>("4").otherwise(0); // get stored value or other value
        printf("num (4): %i\n", num4);

        auto num5 = from_string<int32_t>("invalid"); // will store failure
        if (num5)
            printf("num (5): %i\n", *num5);
        else
            printf("num (5): %s\n", num5.what().c_str());

        printf("num (5): errno %i", num5.error().value());
        (void)getchar();
    }
    return 0;
}
```