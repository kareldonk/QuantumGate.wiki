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

### Values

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
    KEM_NEWHOPE = 1010,
    KEM_MCELIECE = 1100
};
```

### Values

| Name | Description |
| --- | --- |
| `Unknown` | Unspecified or unknown. |
| `ECDH_PRIME256V1` | Elliptic Curve Diffie Hellman key exchange based on the Prime 256V1 curve. |
| `ECDH_SECP521R1` | Elliptic Curve Diffie Hellman key exchange based on the secp521r1 curve. |
| `ECDH_X25519` | Elliptic Curve Diffie Hellman key exchange based on [Curve25519](https://en.wikipedia.org/wiki/Curve25519). |
| `ECDH_X448` | Elliptic Curve Diffie Hellman key exchange based on [Curve448](https://en.wikipedia.org/wiki/Curve448). |
| `KEM_NTRUPRIME` | Key Encapsulation Mechanism key exchange based on the [NTRU Prime](https://ntruprime.cr.yp.to/) post-quantum algorithm. |
| `KEM_NEWHOPE` | Key Encapsulation Mechanism key exchange based on the [New Hope](https://newhopecrypto.org/) post-quantum algorithm. |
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

### Values

| Name | Description |
| --- | --- |
| `Unknown` | Unspecified or unknown. |
| `AES256_GCM` | [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) stream cipher in 256 bit combined with [GCM](https://en.wikipedia.org/wiki/Galois/Counter_Mode) message authentication code. |
| `CHACHA20_POLY1305` | [ChaCha20](https://en.wikipedia.org/wiki/Salsa20#ChaCha_variant) stream cipher combined with [Poly1305](https://en.wikipedia.org/wiki/Poly1305) message authentication code. |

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

### Values

| Name | Description |
| --- | --- |
| `Unknown` | Unspecified or unknown. |
| `DEFLATE` | Compression based on the [Deflate](https://en.wikipedia.org/wiki/DEFLATE) algorithm. |
| `ZSTANDARD` | Compression based on the [zstandard](https://en.wikipedia.org/wiki/Zstandard) algorithm. |