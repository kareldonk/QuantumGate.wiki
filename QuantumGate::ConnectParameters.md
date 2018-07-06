`QuantumGate::ConnectParameters` is a `struct` that contains settings for connecting to another peer on the network.

### Definition

```cpp
struct ConnectParameters
{
    IPEndPoint PeerIPEndpoint;
    std::optional<ProtectedBuffer> GlobalSharedSecret;

    struct
    {
        UInt8 Hops{ 0 };
        std::optional<PeerLUID> ViaPeer;
    } Relay;

    ConnectCallback ConnectFunction{ nullptr };
    DisconnectCallback DisconnectFunction{ nullptr };
};
```

### Member variables

| Name | Description |
| --- | --- |
| `PeerIPEndpoint` | A `QuantumGate::IPEndPoint` object containing the endpoint to connect to. See [`QuantumGate::IPEndPoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPEndPoint) for more details. |
| `GlobalSharedSecret` | An optional `QuantumGate::ProtectedBuffer` object containing the global shared secret that the peer is configured with. If a default global shared secret was specified in the [`QuantumGate::StartupParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::StartupParameters) for the local instance, it gets overridden for this connection. If this member variable is not specified (i.e. the `std::optional` is empty), and a default global shared secret was specified in the [`QuantumGate::StartupParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::StartupParameters) then that one gets used. If an empty buffer is specified (i.e. the `std::optional` contains an empty `QuantumGate::ProtectedBuffer`) then no global shared secret will be used. |
| `Relay::Hops` | The number of hops to establish a relayed connection. A value of `0`, which is the default, means that no relay will be  used (direct connection). See [QuantumGate Relays](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Relays) for more details. |
| `Relay::ViaPeer` | Optionally the `QuantumGate::PeerLUID` of an existing connected peer through which to establish the relayed connection. If none is specified, QuantumGate will randomly choose an existing connection if available. For single hops this parameter gets ignored. See [QuantumGate Relays](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Relays) for more details. |
| `ConnectFunction` | A `QuantumGate::ConnectCallback` object containing the function to call when the connection was successful or unsuccessful. Defaults to `nullptr`. This function doesn't get called when an existing connection is re-used. See [QuantumGate Callbacks](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Callbacks) for more details. |
| `DisconnectFunction` | A `QuantumGate::DisconnectCallback` object containing the function to call when the connection closes after having been established. Defaults to `nullptr`. This function doesn't get called when an existing connection is re-used. See [QuantumGate Callbacks](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Callbacks) for more details. |
