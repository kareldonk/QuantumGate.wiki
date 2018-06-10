Returns details for a specific peer on the instance.

### Signature

```cpp
Result<PeerDetails> GetPeerDetails(const PeerLUID pluid) const noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `pluid` | The Locally Unique Identifier of the peer to return the details for. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object containing, upon successful completion, a [`QuantumGate::PeerDetails`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerDetails) object with information about the peer. The `QuantumGate::Result` object will be equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::NotRunning` | The operation failed because the instance isn't running. |
| `QuantumGate::ResultCode::PeerNotReady` | The operation failed because the peer wasn't yet ready (it may still be connecting or was disconnected). |
| `QuantumGate::ResultCode::PeerNotFound` | The operation failed because the peer wasn't found. |