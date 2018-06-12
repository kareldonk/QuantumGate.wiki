`QuantumGate::IPAddress` is a class that represents an IP address.

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IPAddress) | Constructs an `IPAddress` object. |
| `operator=` | Assigns a value from another `IPAddress`. |
| [`GetBinary`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::GetBinary) | Returns the IP address in binary form. |
| [`GetFamily`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::GetFamily) | Returns the address family. |
| [`GetString`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::GetString) | Returns the IP address in string format. |
| [`GetCString`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::GetCString) | Returns a pointer to a null-terminated character array containing the IP address. |
| `operator==`, `operator!=` | Compares the `IPAddress` to another. |
| `operator<<` | Outputs the `IPAddress` to the stream. |
| [`TryParse`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::TryParse) | Attempts to parse an IP address from a string. |
| [`TryParseMask`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::TryParseMask) | Attempts to parse an IP address mask from a string. |
| [`AnyIPv4`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::AnyIPv4) | Returns the IPv4 any address. |
| [`AnyIPv6`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::AnyIPv6) | Returns the IPv6 any address. |
| [`LoopbackIPv4`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::LoopbackIPv4) | Returns the IPv4 loopback address. |
| [`LoopbackIPv6`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::LoopbackIPv6) | Returns the IPv6 loopback address. |
| [`Broadcast`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::Broadcast) | Returns the IPv4 broadcast address. |
