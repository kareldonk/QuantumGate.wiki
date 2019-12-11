Returns a collection of all peer access settings for the instance.

### Signature

```cpp
Result<Vector<PeerAccessSettings>> GetAllPeers() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result contains a `QuantumGate::Vector` collection of [`QuantumGate::Access::PeerAccessSettings`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::PeerAccessSettings) for the instance.
