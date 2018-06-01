`QuantumGate::StartupParameters` is a `struct` used to start a local instance of QuantumGate. It is used to configure the local instance on startup.

### Members

| Type | Name | Description |
| --- | --- | --- |
| `QuantumGate::PeerUUID` | `UUID` | The UUID for the local peer. This will uniquely identify this instance on the network. This UUID can be shared with other peers for identification and authentication purposes along with the associated public key. |
| `QuantumGate::PeerKeys` | `Keys` | The private and public keys for the local peer. Used for authentication purposes together with the associated peer UUID. |
| `QuantumGate::ProtectedBuffer` | `GlobalSharedSecret` | The global shared secret to use for all connections with peers (in addition to each individual shared secret key for every peer, which is unique for every session). Note that connecting peers also need to have the same global shared secret configured for connections to succeed. |
| `QuantumGate::Algorithms` | `SupportedAlgorithms` | The supported algorithms. |
| `bool` | `RequireAuthentication` | Whether authentication is required for connecting peers. Defaults to `true`. |
| `bool` | `EnableListeners` | Whether to enable listening for incoming connections on startup. Defaults to `false`. |
| `std::vector<QuantumGate::UInt16>` | `ListenerPorts` | Which ports to listen on. |
| `bool` | `NATTraversal` | Whether NAT traversal is enabled. Defaults to `false`. |
| `bool` | `EnableRelays` | Whether to enable relays on startup.  Defaults to `false`. |
| `bool` | `EnableExtenders` | Whether to enable extenders on startup. Defaults to `false`. |