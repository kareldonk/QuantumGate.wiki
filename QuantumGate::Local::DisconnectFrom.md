Initiates disconnection from a peer on the network and either returns immediately (1) or blocks until the peer is disconnected or the attempt failed (2). The optional `DisconnectCallback` function gets called when the peer was disconnected (1).

### Signature

1) ```cpp
   Result<> DisconnectFrom(const PeerLUID pluid,
                           DisconnectCallback&& function) noexcept;
   ```
2) ```cpp
   Result<> DisconnectFrom(const PeerLUID pluid) noexcept;
   ```

### Parameters

| Name | Description |
| --- | --- |
| `pluid` | A `QuantumGate::PeerLUID` with the Locally Unique Identifier of the connected peer. |
| `function` | A `QuantumGate::DisconnectCallback` object containing the function to call when the connection closes. See [QuantumGate Callbacks](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Callbacks) for more details. This parameter can be `nullptr`. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::PeerNotFound` | The operation failed because the peer wasn't found. |
| `QuantumGate::ResultCode::NotRunning` | The operation failed because the instance isn't running. |