`QuantumGate::StartupParameters` is a `struct` used to start a local instance of QuantumGate. It is used to configure the local instance on startup.

### Definition

```cpp
struct StartupParameters
{
    PeerUUID UUID;
    std::optional<PeerKeys> Keys;
    std::optional<ProtectedBuffer> GlobalSharedSecret;
    Algorithms SupportedAlgorithms;
    bool RequireAuthentication{ true };
    bool EnableListeners{ false };
    std::vector<UInt16> TCPListenerPorts{ 999 };
    bool EnableNATTraversal{ false };
    bool EnableRelays{ false };
    bool EnableExtenders{ false };
};
```

### Member variables

| Name | Description |
| --- | --- |
| `UUID` | The UUID for the local peer. This will uniquely identify this instance on the network. This UUID can be shared with other peers for identification and authentication purposes along with the associated public key. |
| `Keys` | The private and public keys for the local peer. Used for authentication purposes together with the associated peer UUID. |
| `GlobalSharedSecret` | The global shared secret to use for all connections with peers (in addition to each individual shared secret key for every peer, which is unique for every session). Note that connecting peers also need to have the same global shared secret configured for connections to succeed. |
| `SupportedAlgorithms` | The supported algorithms. See [`QuantumGate::Algorithms`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Algorithms) for more details. |
| `RequireAuthentication` | Whether authentication is required for connecting peers. Defaults to `true`. Note that when authentication is required, the UUIDs and associated public keys need to be registered for all connecting peers through the `QuantumGate::AccessManager`. |
| `EnableListeners` | Whether to enable listening for incoming connections on startup. Defaults to `false`. |
| `TCPListenerPorts` | Which TCP port(s) to listen on. Defaults to `999`. |
| `EnableNATTraversal` | Whether NAT traversal is enabled. Defaults to `false`. |
| `EnableRelays` | Whether to enable relays on startup.  Defaults to `false`. |
| `EnableExtenders` | Whether to enable extenders on startup. Defaults to `false`. |