`QuantumGate::IPAddress` is a class that represents an IP address.

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IPAddress) | Constructs an `IPAddress` object. |
| `operator=` | Assigns a value from another `IPAddress`. |
| [`GetBinary`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::GetBinary) | Returns the IP address in binary form. |
| [`GetFamily`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::GetFamily) | Returns the address family. |
| [`GetString`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::GetString) | Returns the IP address in string format. |
| [`GetHash`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::GetHash) | Returns a hash of the IP address. |
| `operator==`, `operator!=` | Compares the `IPAddress` to another. |
| `operator<<` | Outputs the `IPAddress` to the stream. |
| [`TryParse`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::TryParse) | Attempts to parse an IP address from a string. |
| [`TryParseMask`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::TryParseMask) | Attempts to parse an IP address mask from a string. |
| [`CreateMask`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::CreateMask) | Creates an IP address mask given the CIDR leading bits. |
| [`AnyIPv4`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::AnyIPv4) | Returns the IPv4 any address. |
| [`AnyIPv6`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::AnyIPv6) | Returns the IPv6 any address. |
| [`LoopbackIPv4`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::LoopbackIPv4) | Returns the IPv4 loopback address. |
| [`LoopbackIPv6`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::LoopbackIPv6) | Returns the IPv6 loopback address. |
| [`IsMask`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsMask) | Checks whether the IP address is a mask. |
| [`IsClassA`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsClassA) | Checks whether the IP address is a class A address. |
| [`IsClassB`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsClassB) | Checks whether the IP address is a class B address. |
| [`IsClassC`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsClassC) | Checks whether the IP address is a class C address. |
| [`IsClassD`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsClassD) | Checks whether the IP address is a class D address. |
| [`IsClassE`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsClassE) | Checks whether the IP address is a class E address. |
| [`IsLocal`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsLocal) | Checks whether the IP address is in a local address space. |
| [`IsMulticast`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsMulticast) | Checks whether the IP address is in a multicast address space. |
| [`IsPublic`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsPublic) | Checks whether the IP address is in the public address space. |
| [`IsReserved`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsReserved) | Checks whether the IP address is in a reserved address space. |