`QuantumGate::Result` is a class that represents a return value from a function or operation. Many functions in the QuantumGate API return a `QuantumGate::Result` object containing an error code and optionally a value. The error codes and the value types can differ depending on the function being used. Refer to the documentation of the function in question for more details on its return values.

### Member functions

#### General

| Name | Description |
| --- | --- |
| [`Constructor`]() | Creates a `QuantumGate::Result` object. |
| [`Code`]() | Returns the error code. |
| [`Description`]() | Returns a description of the error code. |
| [`Category`]() | Returns the error category. |
| [`HasValue`]() | Returns whether the object holds a value. |
| [`Value`]() | Returns a reference to the value. |
| `operator*`, `operator->` | Returns a reference or pointer to the value. |
| [`Succeeded`]() | Returns whether the operation succeeded or executes a lambda function. |
| [`Failed`]() | Return whether the operation failed or executes a lambda function. |
| `operator bool` | Returns whether the operation succeeded. |
| `operator==`, `operator!=` | Compares the result to a `QuantumGate::ResultCode` or a `std::error_code`. |
| [`Clear`]() | Clears the error code and value and restores the default. |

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
    if (result.Succeeded())
    {
        // Success
    }
    else
    {
        std::wcout << L"Startup failed (" << result.Category() << L" : " << result.Code() <<
        L" : " << result.Description() << L")";
    }

    return 0;
}
```

