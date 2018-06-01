The following algorithms are supported by QuantumGate. Please note that supported algorithms are not yet final and can change.

### Hashing algorithms

Hashing algorithms can be specified using the following `enum` definition.

```cpp
enum class HashingAlgorithm : UInt16
{
    Unknown = 0,
    SHA256 = 10,
    SHA512 = 20,
    BLAKE2S256 = 30,
    BLAKE2B512 = 40
};
```



