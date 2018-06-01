`QuantumGate::Algorithms` is a `struct` containing algorithm identifiers supported by QuantumGate. For more details on supported algorithm identifiers see [Supported Algorithms](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms).

### Definition

```cpp
struct Algorithms
{
    std::vector<HashingAlgorithm> HashingAlgorithms;
    std::vector<AsymmetricAlgorithm> PrimaryAsymmetricAlgorithms;
    std::vector<AsymmetricAlgorithm> SecondaryAsymmetricAlgorithms;
    std::vector<SymmetricAlgorithm> SymmetricAlgorithms;
    std::vector<CompressionAlgorithm> CompressionAlgorithms;
};
```

### Members

| Name | Description |
| --- | --- |
| `HashingAlgorithms` | A collection of hashing algorithms. |
| `PrimaryAsymmetricAlgorithms` | A collection of asymmetric algorithms used during the primary key exchange phase of the connection handhake. |
| `SecondaryAsymmetricAlgorithms` | A collection of asymmetric algorithms used during the secondary key exchange phase of the connection handshake. |
| `SymmetricAlgorithms` | A collection of symmetric algorithms. |
| `CompressionAlgorithms` | A collection of compression algorithms. |

