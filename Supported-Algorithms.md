The following algorithms are supported by QuantumGate. Please note that **supported algorithms are not yet final and can change before the first major release**.

## Hashing algorithms

Hashing algorithms can be specified using the `QuantumGate::HashingAlgorithm` `enum` definition.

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

### Members

| Name | Description |
| --- | --- |
| `Unknown` | Unspecified or unknown. |
| `SHA256` | The 256-bit version of the [SHA-2](https://en.wikipedia.org/wiki/SHA-2) algorithm. |
| `SHA512` | The 512-bit version of the [SHA-2](https://en.wikipedia.org/wiki/SHA-2) algorithm. |
| `BLAKE2S256` | The 256-bit version of the [BLAKE2](https://en.wikipedia.org/wiki/BLAKE_(hash_function)) algorithm. |
| `BLAKE2B512` | The 512-bit version of the [BLAKE2b](https://en.wikipedia.org/wiki/BLAKE_(hash_function)) algorithm. |

```cpp
enum class AsymmetricAlgorithm : UInt16
{
    Unknown = 0,
    ECDH_256V1 = 10,
    ECDH_SECP521R1 = 20,
    ECDH_X25519 = 30,
    ECDH_X448 = 40,
    KEM_MCELIECE = 50,
    KEM_NTRUPRIME = 60
};
```

```cpp
enum class SymmetricAlgorithm : UInt16
{
    Unknown = 0,
    AES256_GCM = 10,
    CHACHA20_POLY1305 = 20
};
```

```cpp
enum class CompressionAlgorithm : UInt16
{
    Unknown = 0,
    DEFLATE = 10,
    ZSTANDARD = 20
};
```
