`QuantumGate::PeerQueryParameters` is a `struct` used to query a QuantumGate instance for peers. A combination of criteria can be specified through the member variables to match against peers.

### Definition

```cpp
struct PeerQueryParameters
{
     bool OnlyRelays{ false };
     bool OnlyAuthenticated{ false };
     bool ExcludeInboundConnections{ false };
     bool ExcludeOutboundConnections{ false };

     struct Extenders
     {
          enum class IncludeOptions
          {
               NoneOf, AllOf, OneOf
          };

          std::set<ExtenderUUID> UUIDs;
          IncludeOptions Include{ IncludeOptions::NoneOf };
     } Extenders;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `OnlyRelays` | Set to `true` if you want only relayed connections to be returned. The default is `false`, meaning that both normal and relayed connections will be returned. |
| `OnlyAuthenticated` | Set to `true` if you want only authenticated peers to be returned. The default is `false`, meaning that both authenticated and unauthenticated peers will be returned. |
| `ExcludeInboundConnections` | Set to `true` to exclude inbound connections. The default is `false`. |
| `ExcludeOutboundConnections` | Set to `true` to exclude outbound connections. The default is `false`. |
| `Extenders::UUIDs` | A set of extender UUIDs. |
| `Extenders::Include` | The `PeerQueryParameters::Extenders::IncludeOptions` indicating how to use the extender UUIDs in the `Extenders::UUIDs` member variable.<br/><br/>If this value is set to `NoneOf`, then only peers that have **none of** the extenders specified in `Extenders::UUIDs` will be returned.<br/>If this value is set to `AllOf`, then only peers that have **all of** the extenders specified in `Extenders::UUIDs` will be returned.<br/>If this value is set to `OneOf`, then only peers that have **at least one of** the extenders specified in `Extenders::UUIDs` will be returned. |
