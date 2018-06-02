Shuts down and disables the extenders for the instance.

### Signature

```cpp
const Result DisableExtenders() noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::FailedNotRunning` | The operation failed because the QuantumGate instance wasn't running. |

