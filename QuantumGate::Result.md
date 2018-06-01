Many functions in the QuantumGate API return a `QuantumGate::Result` object which is currently a typedef for [`std::error_code`](https://en.cppreference.com/w/cpp/error/error_code). As such, it can be used just like `std::error_code` would.

The `QuantumGate::Result` object can contain one of a few `QuantumGate::ResultCode`s, depending on the function being used. Refer to the documentation of the function in question for more details on its return values.

### Helper functions

There are helper functions to assist with using this type:

```cpp
ResultCode QuantumGate::GetResultCode(const Result& result) noexcept;
```

Use this function to convert a `QuantumGate::Result` into a `QuantumGate::ResultCode`.

```cpp
String QuantumGate::GetResultString(const Result& result) noexcept;
```

Use this function to get a description of the value in the `result`.

### Example

```cpp
#include <iostream>
#include <QuantumGate.h>

int main()
{
    QuantumGate::StartupParameters params;
    // params member assignment here

    QuantumGate::Local qg;
    const auto result = qg.Startup(params);
    if (result == QuantumGate::ResultCode::Succeeded)
    {
        std::wcout << L"Startup successful\r\n";
    }
    else 
    {
        std::wcout << L"Startup failed with code " <<
            QuantumGate::GetResultCode(result) << L" : " <<
            QuantumGate::GetResultString(result) << L"\r\n";
    }

    return 0;
}
```

