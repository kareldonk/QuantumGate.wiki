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
| `GlobalSharedSecret` | An optional `QuantumGate::ProtectedBuffer` object containing the global shared secret that the peer is configured with. If a global shared secret was specified in the `StartupParameters` for the local instance, it gets overridden for this connection. If this member variable is left empty, and a global shared secret was specified in the `StartupParameters` then that one gets used. |
| `Relay::Hops` | The number of hops to establish a relayed connection. See [QuantumGate Relays](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Relays) for more details. A value of `0`, which is the default, means that no relay will be  used (direct connection). |
| `Relay::ViaPeer` | Optionally the `QuantumGate::PeerLUID` of an existing connected peer through which to establish the relayed connection. If none is specified, QuantumGate will randomly choose an existing connection if available. For single hops this parameter gets ignored. |
| `ConnectFunction` | A `QuantumGate::ConnectCallback` object containing the function to call when the connection was successful or unsuccessful. Defaults to `nullptr`. This function doesn't get called when an existing connection is re-used. See [QuantumGate Callbacks](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Callbacks) for more details. |
| `DisconnectFunction` | A `QuantumGate::DisconnectCallback` object containing the function to call when the connection closes after having been established. Defaults to `nullptr`. This function doesn't get called when an existing connection is re-used. See [QuantumGate Callbacks](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Callbacks) for more details. |
