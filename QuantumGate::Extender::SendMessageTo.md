Sends data to a peer on the network.

### Signature

1) ```cpp
   Result<> SendMessageTo(const PeerLUID pluid, Buffer&& buffer,
                          const bool compress = true) const noexcept;
   ```
2) ```cpp
   Result<> SendMessageTo(const PeerLUID pluid, Buffer&& buffer,
                          const SendParameters& params) const noexcept;
   ```
3) ```cpp
   Result<> SendMessageTo(Peer& peer, Buffer&& buffer,
                          const bool compress = true) const noexcept;
   ```
4) ```cpp
   Result<> SendMessageTo(Peer& peer, Buffer&& buffer,
                          const SendParameters& params) const noexcept;
   ```
### Parameters

| Name | Description |
| --- | --- |
| `pluid` | A [`QuantumGate::PeerLUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) with the Locally Unique Identifier of the connected peer. |
| `peer` | A [`QuantumGate::Peer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer) object representing the connected peer. |
| `buffer` | A [`QuantumGate::Buffer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer) object containing the data to send. The size of the buffer should not be greater than the value returned by the [`QuantumGate::Extender::GetMaximumMessageDataSize`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetMaximumMessageDataSize) function. |
| `compress` | Indicates whether to compress the data in the buffer or not. The default value is `true`. |
| `params` | A [`QuantumGate::SendParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::SendParameters) object containing the parameters to use when sending. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::OutOfMemory` | The operation failed because of a memory allocation failure. |
| `QuantumGate::ResultCode::PeerNotFound` | The operation failed because the peer wasn't found. |
| `QuantumGate::ResultCode::PeerNoExtender` | The operation failed because the peer doesn't have the extender running. |
| `QuantumGate::ResultCode::PeerNotReady` | The operation failed because the peer wasn't ready (it may still be connecting or was disconnected). |
| `QuantumGate::ResultCode::PeerSendBufferFull` | The operation failed because the send buffer for the peer is full. Retry sending later. |
| `QuantumGate::ResultCode::NotRunning` | The operation failed because either the local instance or the extender isn't running. |