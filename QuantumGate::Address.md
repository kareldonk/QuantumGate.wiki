`QuantumGate::Address` is a class that represents a network address. Every peer on the QuantumGate network has an address that can be used to connect to them.

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::Address) | Constructs an `Address` object. |
| `operator=` | Assigns a value from another `Address`. |
| [`GetType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::GetType) | Returns the the address type. |
| [`GetFamily`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::GetFamily) | Returns the address family. |
| [`GetIPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::GetIPAddress) | Returns a reference to the contained IP address. |
| [`GetBTHAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::GetBTHAddress) | Returns a reference to the contained Bluetooth address. |
| [`GetString`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::GetString) | Returns the address in string format. |
| [`GetHash`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::GetHash) | Returns a hash of the address. |
| [`TryParse`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::TryParse) | Attempts to parse an address from a string. |
| `operator==`, `operator!=` | Compares the `Address` to another. |
| `operator<<` | Outputs the `Address` to the stream. |

