`QuantumGate::IPAddress` is a class that represents an IP address.

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`]() | Constructs an `IPAddress` object. |
| `operator=` | Assigns a value from another `IPAddress`. |
| [`GetBinary`]() | Returns the IP address in binary form. |
| [`GetFamily`]() | Returns the address family. |
| [`GetString`]() | Returns the IP address in string format. |
| [`GetCString`]() | Returns the IP address in string format. |
| `operator==`, `operator!=` | Compares the `IPAddress` to another. |
| `operator<<` | Outputs the `IPAddress` to the stream. |
| [`TryParse`]() | Attempts to parse an IP address from a string. |
| [`TryParseMask`]() | Attempts to parse an IP address mask from a string. |
| [`AnyIPv4`]() | Returns the IPv4 any address. |
| [`AnyIPv6`]() | Returns the IPv6 any address. |
| [`LoopbackIPv4`]() | Returns the IPv4 loopback address. |
| [`LoopbackIPv6`]() | Returns the IPv6 loopback address. |
| [`Broadcast`]() | Returns the IPv4 broadcast address. |
