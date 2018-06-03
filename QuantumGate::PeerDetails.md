`QuantumGate::PeerDetails` is a `struct` that contains details about a peer.

### Definition

```cpp
struct PeerDetails
{
    PeerUUID PeerUUID;
    PeerConnectionType ConnectionType{ PeerConnectionType::Unknown };
    bool IsAuthenticated{ false };
    bool IsRelayed{ false };
    IPEndPoint LocalIPEndpoint;
    IPEndPoint PeerIPEndpoint;
    std::pair<UInt8, UInt8> PeerProtocolVersion{ 0u, 0u };
    UInt64 LocalSessionID{ 0 };
    UInt64 PeerSessionID{ 0 };
    std::chrono::milliseconds ConnectedTime{ 0 };
    SizeT BytesReceived{ 0 };
    SizeT BytesSent{ 0 };
    SizeT ExtendersBytesReceived{ 0 };
    SizeT ExtendersBytesSent{ 0 };
};
```

### Member variables

| Name | Description |
| --- | --- |
| `PeerUUID ` | The Universally Unique Identifier of the peer on the QuantumGate network. |
| `ConnectionType` | The connection type. See [QuantumGate Types](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more information. |
| `IsAuthenticated` | Indicates whether the peer is authenticated. |
| `IsRelayed` | Indicates whether the connection to the peer is relayed. |
| `LocalIPEndpoint` | The local endpoint of the peer. |
| `PeerIPEndpoint` | The remote endpoint of the peer. |
| `PeerProtocolVersion` | The QuantumGate protocol version of the peer. |
| `LocalSessionID` | The local session ID. This is a cryptographic ID which is unique for every connection. |
| `PeerSessionID` | The peer session ID. This is a cryptographic ID which is unique for every connection. |
| `ConnectedTime` | The number of milliseconds that the peer has been connected. |
| `BytesReceived` | The number of bytes received from the peer. |
| `BytesSent` | The number of bytes sent to the peer. |
| `ExtendersBytesReceived` | The number of bytes of extender data received from the peer. |
| `ExtendersBytesSent` | The number of bytes of extender data sent to the peer. |

