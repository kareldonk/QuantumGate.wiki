Removes access settings for a peer from the instance.

### Signature

```cpp
Result<> RemovePeer(const PeerUUID& puuid) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `puuid` | The Universally Unique Identifier of the peer for which to remove access settings. See [`QuantumGate::UUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID) for more details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::InvalidArgument` | The operation failed because an invalid argument was passed through. The UUID may not be valid. |
| `QuantumGate::ResultCode::PeerNotFound` | The operation failed because the peer wasn't found. |
