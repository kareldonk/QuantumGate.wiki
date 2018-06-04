Sets the post-startup callback function. It's only possible to set this callback function when the extender isn't running. 

This callback function gets called by the QuantumGate instance hosting the extender after it has completed starting up the extender and the extender has entered the running state. **The extender should generally only begin interactions with the QuantumGate instance after this function has been called.**

It's not required to set this callback function.

### Signature

```cpp
const Result SetPostStartupCallback(ExtenderPostStartupCallback&& function) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `function` | A `QuantumGate::ExtenderPostStartupCallback` object containing the function that should be called. See [QuantumGate Callbacks](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Callbacks) for more information. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object containing one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. The extender may have been running. |
| `QuantumGate::ResultCode::FailedInvalidArgument` | The operation failed because an invalid argument was passed in. |