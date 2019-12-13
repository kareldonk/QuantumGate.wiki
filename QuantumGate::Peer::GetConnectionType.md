Gets the connection type. See [`QuantumGate::Peer::ConnectionType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more information.

### Signature

```cpp
Result<ConnectionType> GetConnectionType() const noexcept;
```
### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) containing, upon successful completion, the connection type of the peer.

The `QuantumGate::Result` object will equal one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::PeerNotReady` | The operation failed because the peer wasn't ready. The connection to the peer may still be in the process of being established or may have been disconnected. |
