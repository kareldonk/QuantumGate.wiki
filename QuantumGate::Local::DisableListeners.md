Disables the specified listeners for the instance. If the QuantumGate instance is running the listeners are shut down while the instance keeps running. When the listeners are disabled the instance won't be able to accept incoming connections. Existing connections are unaffected.

### Signature

```cpp
Result<> DisableListeners(const ListenerType type) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `type` | The listener type for which to disable listeners. See [`QuantumGate::Local::ListenerType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::FailedNotRunning` | The operation failed because the QuantumGate instance wasn't running. |

