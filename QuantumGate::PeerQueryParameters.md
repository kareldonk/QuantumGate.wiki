`QuantumGate::PeerQueryParameters` is a `struct` used to query a QuantumGate instance for peers. A combination of criteria can be specified through the member variables to match against peers.

### Definition

```cpp
struct PeerQueryParameters
{
     enum class RelayOptions
     {
          Both, NotRelayed, Relayed
     };

     RelayOptions Relays{ RelayOptions::Both };

     enum class AuthenticationOptions
     {
          Both, NotAuthenticated, Authenticated
     };

     AuthenticationOptions Authentication{ AuthenticationOptions::Both };

     enum class ConnectionOptions
     {
          Both, Inbound, Outbound
     };

     ConnectionOptions Connections{ ConnectionOptions::Both };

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
| `Relays` | The `PeerQueryParameters::RelayOptions`. Set to `Relayed` if you want only relayed connections to be returned, or `NotRelayed` if you want only normal connections to be returned. The default is `Both`, meaning that both normal and relayed connections will be returned. |
| `Authentication` | The `PeerQueryParameters::AuthenticationOptions`. Set to `Authenticated` if you want only authenticated peers to be returned, or `NotAuthenticated` if you want only unauthenticated peers to be returned. The default is `Both`, meaning that both authenticated and unauthenticated peers will be returned. |
| `Connections` | The `PeerQueryParameters::ConnectionOptions`. Set to `Inbound` if you want only inbound connections to be returned, or `Outbound` if you want only outbound connections to be returned. The default is `Both`, meaning that both inbound and outbound connections will be returned. |
| `Extenders::UUIDs` | A set of extender UUIDs. |
| `Extenders::Include` | The `PeerQueryParameters::Extenders::IncludeOptions` indicating how to use the extender UUIDs in the `Extenders::UUIDs` member variable.<br/><br/>If this value is set to `NoneOf`, then only peers that have **none of** the extenders specified in `Extenders::UUIDs` will be returned.<br/>If this value is set to `AllOf`, then only peers that have **all of** the extenders specified in `Extenders::UUIDs` will be returned.<br/>If this value is set to `OneOf`, then only peers that have **at least one of** the extenders specified in `Extenders::UUIDs` will be returned. |
