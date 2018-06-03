Returns details for a specific peer on the instance.

### Signature

```cpp
const std::pair<Result, std::optional<PeerDetails>>
    GetPeerDetails(const PeerLUID pluid) const noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `pluid` | The Locally Unique Identifier of the peer to return the details for. |

### Return values

Returns a `std::pair` object containing a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object and optionally (upon successful completion) a [`QuantumGate::PeerDetails`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerDetails) object with information about the peer. The `QuantumGate::Result` object can contain one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::FailedNotRunning` | The operation failed because the instance isn't running. |
| `QuantumGate::ResultCode::PeerNotReady` | The operation failed because the peer wasn't yet ready (it may still be connecting or was disconnected). |
| `QuantumGate::ResultCode::PeerNotFound` | The operation failed because the peer wasn't found. |