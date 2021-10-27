`QuantumGate::Peer` is a class that represents a peer on the local QuantumGate instance. Using the constructor you can only create an empty `QuantumGate::Peer` object, but you can use the [`QuantumGate::Local::GetPeer()`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetPeer) and [`QuantumGate::Extender::GetPeer()`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetPeer) member functions to get a valid `QuantumGate::Peer` object that represents a connected peer to the local instance.

### Member functions

#### General

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::Peer) | Constructs a `QuantumGate::Peer` object. |
| `operator=` | Move assigns a value from another `Peer`. |
| `operator bool` | Returns whether the object contains a valid peer. |
| [`HasPeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::HasPeer) | Returns whether the object contains a valid peer. |
| [`GetDetails`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetDetails) | Gets information about a peer such as the properties of the connection and IP addresses. |

#### IDs

| Name | Description |
| --- | --- |
| [`GetLUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetLUID) | Gets the Locally Unique Identifier of the peer. |
| [`GetUUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetUUID) | Gets the Universally Unique Identifier of the peer on the QuantumGate network. |
| [`GetLocalSessionID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetLocalSessionID) | Gets the local session ID.  |
| [`GetPeerSessionID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetPeerSessionID) | Gets the peer session ID.  |

#### Connection

| Name | Description |
| --- | --- |
| [`IsConnected`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::IsConnected) | Checks whether or not the peer is (still) connected to the local instance. |
| [`GetConnectionType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetConnectionType) | Gets the connection type. |
| [`GetConnectionAlgorithms`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetConnectionAlgorithms) | Gets the algorithms used during the connection to the peer. |
| [`GetConnectedTime`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetConnectedTime) | Gets the number of milliseconds that the peer has been connected. |
| [`GetPeerProtocolVersion`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetPeerProtocolVersion) | Gets the QuantumGate protocol version of the peer. |
| [`GetAuthenticated`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetAuthenticated) | Checks whether or not the peer is authenticated. |
| [`GetRelayed`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetRelayed) | Checks whether or not the connection to the peer is relayed. |
| [`GetSuspended`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetSuspended) | Checks whether or not the connection to the peer is suspended. |
| [`GetUsingGlobalSharedSecret`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetUsingGlobalSharedSecret) | Checks whether or not a Global Shared Secret is used for the connection to the peer. |
| [`GetLocalIPEndpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetLocalIPEndpoint) | Gets the  local endpoint of the peer. |
| [`GetPeerIPEndpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetPeerIPEndpoint) | Gets the remote endpoint of the peer. |

#### Data Transfer

| Name | Description |
| --- | --- |
| [`GetBytesReceived`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetBytesReceived) | Gets the number of bytes received from the peer. |
| [`GetBytesSent`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetBytesSent) | Gets the number of bytes sent to the peer. |
| [`GetExtendersBytesReceived`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetExtendersBytesReceived) | Gets the number of bytes of extender data received from the peer. |
| [`GetExtendersBytesSent`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer::GetExtendersBytesSent) | Gets the number of bytes of extender data sent to the peer. |
