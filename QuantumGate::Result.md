Many functions in the QuantumGate API return a `QuantumGate::Result` object which is currently a typedef for [`std::error_code`](https://en.cppreference.com/w/cpp/error/error_code). As such, it can be used just like `std::error_code` would.

The `QuantumGate::Result` object can contain one of a few `QuantumGate::ResultCode`s, depending on the function being used. Refer to the documentation of the function in question for more details on its return values.

### Helper functions

There's one helper function to assist with using this type:

```cpp
ResultCode QuantumGate::GetResultCode(const Result& result) noexcept;
```

Use this function to convert a `QuantumGate::Result` into a `QuantumGate::ResultCode`.

### Example

```cpp
#include "QuantumGate.h"

int main()
{
    QuantumGate::StartupParameters params;
    // params member assignment here

    QuantumGate::Local qg;
    const auto result = qg.Startup(params);
    if (result == QuantumGate::ResultCode::Succeeded)
    {
        // Success
    }
    else 
    {
        // Failed
    }

    return 0;
}
```

