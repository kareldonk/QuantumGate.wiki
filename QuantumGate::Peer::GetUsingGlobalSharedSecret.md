Checks whether or not a [Global Shared Secret](https://github.com/kareldonk/QuantumGate/wiki/Global-Shared-Secret) is used for the connection to the peer.

### Signature

```cpp
Result<bool> GetUsingGlobalSharedSecret() const noexcept;
```
### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) containing, upon successful completion, a `bool` value indicating whether the connection to the peer is using a Global Shared Secret (`true`) or not (`false`).

The `QuantumGate::Result` object will equal one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::PeerNotReady` | The operation failed because the peer wasn't ready. The connection to the peer may still be in the process of being established or may have been disconnected. |
