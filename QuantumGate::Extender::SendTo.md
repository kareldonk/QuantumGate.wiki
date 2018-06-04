Sends data to a peer on the network.

### Signature

```cpp
const Result SendTo(const PeerLUID pluid, Buffer&& buffer,
                    const bool compress = true) const;
```

### Parameters

| Name | Description |
| --- | --- |
| `pluid` | A [`QuantumGate::PeerLUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) with the Locally Unique Identifier of the connected peer. |
| `buffer` | A [`QuantumGate::Buffer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) object containing the data to send. The size of the buffer should not be greater than the value returned by the [`QuantumGate::Extender::GetMaximumSendBufferSize`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetMaximumSendBufferSize) function. |
| `compress` | Indicates whether to compress the data in the buffer or not. The default value is `true`. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object containing one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::PeerNotFound` | The operation failed because the peer wasn't found. |
| `QuantumGate::ResultCode::PeerNoExtender` | The operation failed because the peer doesn't have the extender running. |
| `QuantumGate::ResultCode::PeerNotReady` | The operation failed because the peer wasn't ready (it may still be connecting or was disconnected). |
| `QuantumGate::ResultCode::FailedNotRunning` | The operation failed because either the local instance or the extender isn't running. |