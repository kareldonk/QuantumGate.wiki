Updates the access settings for a peer on the instance.

### Signature

```cpp
Result<> UpdatePeer(PeerAccessSettings&& pas) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `pas` | The access settings for the peer. See [`QuantumGate::Access::PeerAccessSettings`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::PeerAccessSettings) for more details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::InvalidArgument` | The operation failed because an invalid argument was passed through. The UUID and the public key may not belong together. |
| `QuantumGate::ResultCode::PeerNotFound` | The operation failed because the peer wasn't found. |
