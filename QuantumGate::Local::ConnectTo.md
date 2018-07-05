Initiates a connection to a peer on the network. If there was an existing connection to that peer, that connection is re-used. When the connection is established, or when it fails, the optional `ConnectCallback` function gets called. When a successfully established connection breaks, the optional `DisconnectCallback` function gets called.

### Signature

```cpp
Result<std::pair<PeerLUID, bool>> ConnectTo(ConnectParameters&& params) noexcept;
```
### Parameters

| Name | Description |
| --- | --- |
| `params` | A [`QuantumGate::ConnectParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ConnectParameters) object containing the connection parameters. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) containing a `std::pair` with a [`QuantumGate::PeerLUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) and a `bool`. The `QuantumGate::PeerLUID` contains the Locally Unique Identifier of the peer upon successful initiation of the connection. The `bool` value indicates whether an existing connection was reused (`true` if so). The `QuantumGate::Result` object will equal one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::FailedRetry` | The operation failed but a retry can be successful. |
| `QuantumGate::ResultCode::NotRunning` | The operation failed because the instance isn't running. |
| `QuantumGate::ResultCode::NotAllowed` | The operation failed because a connection to the specified endpoint is not allowed by the configured security and access settings. |
| `QuantumGate::ResultCode::NoPeersForRelay` | The operation failed because there were no connected peers through which to establish a relayed connection. |

