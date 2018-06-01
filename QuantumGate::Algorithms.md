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

### Example

```cpp

   QuantumGate::Algorithms algs;
   algs.HashingAlgorithms = {
      QuantumGate::HashingAlgorithm::BLAKE2B512
   };
   algs.PrimaryAsymmetricAlgorithms = {
      QuantumGate::AsymmetricAlgorithm::ECDH_X25519
      QuantumGate::AsymmetricAlgorithm::ECDH_X448
   };
   algs.SecondaryAsymmetricAlgorithms = {
      QuantumGate::AsymmetricAlgorithm::KEM_NTRUPRIME
   };
   algs.SymmetricAlgorithms = {
      QuantumGate::SymmetricAlgorithm::CHACHA20_POLY1305
   };
   algs.CompressionAlgorithms = {
      QuantumGate::CompressionAlgorithm::ZSTANDARD
   };
```