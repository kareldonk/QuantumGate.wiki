`QuantumGate::Algorithms` is a `struct` containing algorithm identifiers supported by QuantumGate. For more details on supported algorithm identifiers see [Supported Algorithms](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms).

### Definition

```cpp
struct Algorithms
{
    std::set<Algorithm::Hash> Hash;
    std::set<Algorithm::Asymmetric> PrimaryAsymmetric;
    std::set<Algorithm::Asymmetric> SecondaryAsymmetric;
    std::set<Algorithm::Symmetric> Symmetric;
    std::set<Algorithm::Compression> Compression;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `Hash` | A collection of hashing algorithms. |
| `PrimaryAsymmetric` | A collection of asymmetric algorithms used during the primary key exchange phase of the connection handhake. |
| `SecondaryAsymmetric` | A collection of asymmetric algorithms used during the secondary key exchange phase of the connection handshake. |
| `Symmetric` | A collection of symmetric algorithms. |
| `Compression` | A collection of compression algorithms. |
