Sets the pre-shutdown callback function. It's only possible to set this callback function when the extender isn't running. 

This callback function gets called by the QuantumGate instance hosting the extender right before it's about to shut down the extender. **The extender should generally stop any interactions with the QuantumGate instance after returning from this function and may begin shutting down.**

It's not required to set this callback function.

### Signature

```cpp
const Result SetPreShutdownCallback(ExtenderPreShutdownCallback&& function) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `function` | A `QuantumGate::ExtenderPreShutdownCallback` object containing the function that should be called. See [QuantumGate Callbacks](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Callbacks) for more information. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object containing one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. The extender may have been running. |
| `QuantumGate::ResultCode::FailedInvalidArgument` | The operation failed because an invalid argument was passed in. |