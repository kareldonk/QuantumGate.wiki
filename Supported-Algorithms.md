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

## Asymmetric algorithms

Asymmetric algorithms can be specified using the `QuantumGate::AsymmetricAlgorithm` `enum` definition.

```cpp
enum class AsymmetricAlgorithm : UInt16
{
    Unknown = 0,
    ECDH_PRIME256V1 = 10,
    ECDH_SECP521R1 = 20,
    ECDH_X25519 = 30,
    ECDH_X448 = 40,
    KEM_NTRUPRIME = 1000,
    KEM_MCELIECE = 1100
};
```

| Name | Description |
| --- | --- |
| `Unknown` | Unspecified or unknown. |
| `ECDH_PRIME256V1` | Elliptic Curve Diffie Hellman key exchange based on the [Prime 256V1 curve](https://en.wikipedia.org/wiki/SHA-2). |
| `ECDH_SECP521R1` | Elliptic Curve Diffie Hellman key exchange based on the [SecP521R1 curve](https://en.wikipedia.org/wiki/SHA-2). |
| `ECDH_X25519` | Elliptic Curve Diffie Hellman key exchange based on [Curve25519](https://en.wikipedia.org/wiki/SHA-2). |
| `ECDH_X448` | Elliptic Curve Diffie Hellman key exchange based on [Curve448](https://en.wikipedia.org/wiki/SHA-2). |
| `KEM_NTRUPRIME` | Key Encapsulation Mechanism key exchange based on the [NTRU Prime](https://ntruprime.cr.yp.to/) post-quantum algorithm. |
| `KEM_CLASSIC_MCELIECE` | Key Encapsulation Mechanism key exchange based on the [Classic McEliece](https://classic.mceliece.org/) post-quantum algorithm. |

## Symmetric algorithms

Symmetric algorithms can be specified using the `QuantumGate::SymmetricAlgorithm` `enum` definition.

```cpp
enum class SymmetricAlgorithm : UInt16
{
    Unknown = 0,
    AES256_GCM = 10,
    CHACHA20_POLY1305 = 20
};
```

## Compression algorithms

Compression algorithms can be specified using the `QuantumGate::CompressionAlgorithm` `enum` definition.

```cpp
enum class CompressionAlgorithm : UInt16
{
    Unknown = 0,
    DEFLATE = 10,
    ZSTANDARD = 20
};
```
