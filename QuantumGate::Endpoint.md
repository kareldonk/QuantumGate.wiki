`QuantumGate::Endpoint` is a class that represents an endpoint on the QuantumGate network. All peers on the network can be represented by an endpoint.

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::Endpoint) | Constructs an `Endpoint` object. |
| `operator=` | Assigns a value from another `Endpoint`. |
| [`GetType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetType) | Returns the endpoint type. |
| [`GetProtocol`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetProtocol) | Returns the protocol of the endpoint. |
| [`GetAddressFamily`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetAddressFamily) | Returns the address family of the endpoint. |
| [`GetIPEndpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetIPEndpoint) | Returns a reference to the contained IP endpoint. |
| [`GetBTHEndpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetBTHEndpoint) | Returns a reference to the contained Bluetooth endpoint. |
| [`GetRelayPort`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetRelayPort) | Returns the relay port of the endpoint. |
| [`GetRelayHop`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetRelayHop) | Returns the relay hop position of the endpoint. |
| [`GetString`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetString) | Returns the endpoint in string format. |
| `operator==`, `operator!=` | Compares the `Endpoint` to another. |
| `operator<<` | Outputs the `Endpoint` to the stream. |