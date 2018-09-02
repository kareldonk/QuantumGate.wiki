`QuantumGate::Result` is a class that represents a return value from a function or operation. Many functions in the QuantumGate API return a `QuantumGate::Result` object containing an error code and optionally a value. The error codes and the value types can differ depending on the function being used. Refer to the documentation of the function in question for more details on its return values.

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::Result) | Creates a `QuantumGate::Result` object. |
| [`GetErrorCode`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::GetErrorCode) | Returns the `std::error_code`. |
| [`GetErrorValue`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::GetErrorValue) | Returns the error value. |
| [`GetErrorDescription`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::GetErrorDescription) | Returns a description of the error code. |
| [`GetErrorCategory`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::GetErrorCategory) | Returns the error category. |
| [`GetErrorString`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::GetErrorString) | Returns a formatted string of the error code, error description and error category. |
| [`HasValue`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::HasValue) | Returns whether the object holds a value. |
| [`GetValue`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::GetValue) | Returns a reference to the value. |
| `operator*`, `operator->` | Returns a reference or pointer to the value. |
| [`Succeeded`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::Succeeded) | Returns whether the operation succeeded or executes a lambda function. |
| [`Failed`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::Failed) | Returns whether the operation failed or executes a lambda function. |
| `operator bool` | Returns whether the operation succeeded. |
| `operator==`, `operator!=` | Compares the result to a `QuantumGate::ResultCode` or a `std::error_code`. |
| `operator<<` | Outputs the error category, code and description to the stream. |
| [`Clear`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result::Clear) | Clears the error code and value and restores the default. |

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
        std::wcout << L"Startup successful";
    }
    else
    {
        std::wcout << L"Startup failed (" << result << L")";
    }

    return 0;
}
```

