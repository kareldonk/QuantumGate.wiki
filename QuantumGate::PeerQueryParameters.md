`QuantumGate::PeerQueryParameters` is a `struct` used to query a QuantumGate instance for peers.

### Definition

```cpp
struct PeerQueryParameters
{
     bool OnlyRelays{ false };
     bool OnlyAuthenticated{ false };
     bool ExcludeInboundConnections{ false };
     bool ExcludeOutboundConnections{ false };
};
```

### Member variables

| Name | Description |
| --- | --- |
| `OnlyRelays` | Set to `true` if you want only relayed connections to be returned. The default is `false`, meaning that both normal and relayed connections will be returned. |
| `OnlyAuthenticated` | Set to `true` if you want only authenticated peers to be returned. The default is `false`, meaning that both authenticated and unauthenticated peers will be returned. |
| `ExcludeInboundConnections` | Set to `true` to exclude inbound connections. The default is `false`. |
| `ExcludeOutboundConnections` | Set to `true` to exclude outbound connections. The default is `false`. |
