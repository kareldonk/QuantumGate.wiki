`QuantumGate::UUID` is a class that represents a Universally Unique Identifier. It's used to uniquely identify peers and extenders on the QuantumGate network.

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::UUID) | Constructs a UUID object. |
| [`Create`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::Create) | Creates a random UUID. |
| [`TryParse`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::TryParse) | Attempts to parse a UUID from a given string. |
| [`Set`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::Set) | Sets the value of a UUID object from a given string. |
| `operator=` | Assigns a value from another UUID. |
| [`IsValid`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::IsValid) | Returns whether a UUID is valid. |
| `operator bool` | Returns whether the UUID is valid. |
| [`Verify`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::Verify) | Verifies a UUID against a public key. |
| [`GetType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::GetType) | Returns the type of the UUID. |
| [`GetSignAlgorithm`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::GetSignAlgorithm) | Returns the digital signature algorithm of the UUID. |
| [`GetString`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::GetString) | Returns the UUID in string format. |
| `operator==`, `operator!=` | Compares the UUID to another. |
| `operator<<` | Outputs the UUID to the stream. |
| [`Clear`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID::Clear) | Clears the UUID and restores it to its default empty state. |

