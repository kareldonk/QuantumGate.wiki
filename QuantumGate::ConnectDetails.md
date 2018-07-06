`QuantumGate::ConnectDetails` is a `struct` that contains details about a connection.

### Definition

```cpp
struct ConnectDetails
{
    PeerUUID PeerUUID;
    bool IsAuthenticated{ false };
    bool IsRelayed{ false };
    bool IsUsingGlobalSharedSecret{ false };
};
```

### Member variables

| Name | Description |
| --- | --- |
| `PeerUUID ` | The Universally Unique Identifier of the peer on the QuantumGate network. |
| `IsAuthenticated` | Indicates whether the peer is authenticated. |
| `IsRelayed` | Indicates whether the connection to the peer is relayed. |
| `IsUsingGlobalSharedSecret` | Indicates whether the connection to the peer is using a global shared secret. |
