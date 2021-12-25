Constructs a `QuantumGate::BTHEndpoint` object. 

### Signature

1) ```cpp
   constexpr BTHEndpoint() noexcept;
   ```
2) ```cpp
   constexpr BTHEndpoint(const Protocol protocol, const BTHAddress& addr, const UInt16 port);
   ```
3) ```cpp
   constexpr BTHEndpoint(const Protocol protocol, const BTHAddress& addr, const GUID& scid);
   ```
4) ```cpp
   constexpr BTHEndpoint(const Protocol protocol, const BTHAddress& addr, const UInt16 port,
       const GUID& scid);
   ```
5) ```cpp
   constexpr BTHEndpoint(const Protocol protocol, const BTHAddress& addr, const UInt16 port,
       const GUID& scid, const RelayPort rport, const RelayHop hop);
   ```
6) ```cpp
   BTHEndpoint(const Protocol protocol, const sockaddr_storage* sock_addr);
   ```


### Parameters

| Name | Description |
| --- | --- |
| `protocol` | The protocol to use for the endpoint. See [`QuantumGate::BTHEndpoint::Protocol`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `addr` | The Bluetooth address of the endpoint. See [`QuantumGate::BTHAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BTHAddress) for more details. |
| `port` | The port of the endpoint. If a port is supplied the `scid` parameter should be a null GUID which can be obtained by the [`BTHEndpoint::GetNullServiceClassID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BTHEndpoint::GetNullServiceClassID) member function. |
| `scid` | The service class ID of the endpoint. This can be a custom GUID or the QuantumGate Service Class ID which can be obtained by the [`BTHEndpoint::GetQuantumGateServiceClassID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BTHEndpoint::GetQuantumGateServiceClassID) member function. If a GUID is supplied the `port` parameter should be `0`.|
| `rport` | The relay port of the endpoint. |
| `hop` | The hop count of the endpoint. |
| `saddr` | A pointer to a `sockaddr_storage` object with the endpoint information.  |

### Exceptions

May throw a `std::invalid_argument` exception when the `protocol` or `saddr` parameters are invalid, or when both a `port` and `scid` are specified.