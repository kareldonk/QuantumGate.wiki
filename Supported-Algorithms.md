The following algorithms are supported by QuantumGate. Please note that **supported algorithms are not yet final and can change before the first major release**.

## Hashing algorithms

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

### Members

| Name | Description |
| --- | --- |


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

enum class SymmetricAlgorithm : UInt16
	{
		Unknown = 0,
		AES256_GCM = 10,
		CHACHA20_POLY1305 = 20
	};

	enum class CompressionAlgorithm : UInt16
	{
		Unknown = 0,
		DEFLATE = 10,
		ZSTANDARD = 20
	};

