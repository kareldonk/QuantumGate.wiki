Gets a [`QuantumGate::Peer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer) object representing a (connected) peer on the local instance. Use the [`QueryPeers()`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::QueryPeers) member function to get the peers connected to the local instance.

### Signature

```cpp
Result<Peer> GetPeer(const PeerLUID pluid) const noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `pluid` | The `QuantumGate::PeerLUID` (Locally Unique Identifier) of the peer. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) indicating whether the operation was successful and containing a [`QuantumGate::Peer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer) when successful. The following `Result`s are possible:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::NotRunning` | The operation failed because the instance isn't running. |
| `QuantumGate::ResultCode::PeerNotFound` | The operation failed because the peer wasn't found. The `PeerLUID` may be invalid or the peer may have been disconnected and removed in the mean time. |
