Enables and starts the listeners for the instance. When the listeners are enabled the QuantumGate instance is able to listen for and accept incoming connections from peers.

### Signature

```cpp
const Result EnableListeners() noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::FailedNotRunning` | The operation failed because the QuantumGate instance wasn't running. |

