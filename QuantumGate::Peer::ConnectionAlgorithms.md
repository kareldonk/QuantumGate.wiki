`QuantumGate::Peer::ConnectionAlgorithms` is a `struct` that contains details about the algorithms used for a connection to a peer. These algorithms get negotiated between peers when a connection is made and are chosen from the collection given during startup of the local instance via the [`StartupParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::StartupParameters). See [Supported Algorithms](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms) for more information.

### Definition

```cpp
struct ConnectionAlgorithms
{
    Algorithm::Hash Hash{ Algorithm::Hash::Unknown };
    Algorithm::Asymmetric PrimaryAsymmetric{ Algorithm::Asymmetric::Unknown };
    Algorithm::Asymmetric SecondaryAsymmetric{ Algorithm::Asymmetric::Unknown };
    Algorithm::Symmetric Symmetric{ Algorithm::Symmetric::Unknown };
    Algorithm::Compression Compression{ Algorithm::Compression::Unknown };
};
```

### Member variables

| Name | Description |
| --- | --- |
| `Hash` | The hashing algorithm used for the connection. |
| `PrimaryAsymmetric` | The primary asymmetric algorithm used for the connection. |
| `SecondaryAsymmetric` | The secondary asymmetric algorithm used for the connection. |
| `Symmetric` | The symmetric algorithm used for the connection. |
| `Compression` | The compression algorithm used for the connection. |
