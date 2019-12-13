Gets information about the peer. This function is more efficient when you need to retrieve a number of different pieces of information about a peer at once. In that case use this function instead of the more specific member functions.

### Signature

```cpp
Result<Details> GetDetails() const noexcept;
```
### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) containing, upon successful completion, a [`QuantumGate::Peer::Details`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::Details) object with information about the peer.

The `QuantumGate::Result` object will equal one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::PeerNotReady` | The operation failed because the peer wasn't ready. The connection to the peer may still be in the process of being established or may have been disconnected. |
