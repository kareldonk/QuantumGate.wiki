Constructs a `QuantumGate::IPEndpoint` object. 

### Signature

1) ```cpp
   constexpr IPEndpoint() noexcept;
   ```
2) ```cpp
   constexpr IPEndpoint(const Protocol protocol, const IPAddress& ipaddr, const UInt16 port) noexcept;
   ```
3) ```cpp
   constexpr IPEndpoint(const Protocol protocol, const IPAddress& ipaddr, const UInt16 port,
       const RelayPort rport, const RelayHop hop) noexcept;
   ```
4) ```cpp
   IPEndpoint(const Protocol protocol, const sockaddr_storage* addr);
   ```

### Parameters

| Name | Description |
| --- | --- |
| `protocol` | The protocol to use for the endpoint. See [`QuantumGate::IPEndpoint::Protocol`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `ipaddr` | The IP address of the endpoint. See [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) for more details. |
| `port` | The TCP/UDP port of the endpoint. |
| `rport` | The relay port of the endpoint. |
| `hop` | The hop count of the endpoint. |
| `addr` | A pointer to a `sockaddr_storage` object with the endpoint information.  |

### Exceptions

May throw a `std::invalid_argument` exception when the `addr` parameter is invalid.