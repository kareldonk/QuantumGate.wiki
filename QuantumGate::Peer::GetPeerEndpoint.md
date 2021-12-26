Gets the remote endpoint of the peer.

### Signature

```cpp
Result<Endpoint> GetPeerEndpoint() const noexcept;
```
### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) containing, upon successful completion, a [`QuantumGate::Endpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint) value with the remote endpoint of the peer.

The `QuantumGate::Result` object will equal one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::PeerNotReady` | The operation failed because the peer wasn't ready. The connection to the peer may still be in the process of being established or may have been disconnected. |
