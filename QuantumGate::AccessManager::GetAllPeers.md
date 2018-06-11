Returns a collection of all peer access settings for the instance.

### Signature

```cpp
Result<std::vector<PeerAccessSettings>> GetAllPeers() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result contains a `std::vector` collection of [`QuantumGate::PeerAccessSettings`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerAccessSettings) for the instance.
