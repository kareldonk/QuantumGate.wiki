Constructs a `QuantumGate::IPEndPoint` object. 

### Signature

```cpp
IPEndPoint() noexcept;
```
```cpp
IPEndPoint(const IPAddress& ipaddr, const UInt16 port) noexcept;
```
```cpp
IPEndPoint(const IPAddress& ipaddr, const UInt16 port,
    const RelayPort rport, const RelayHop hop) noexcept;
```
```cpp
IPEndPoint(const sockaddr_storage* addr);
```

### Parameters

| Name | Description |
| --- | --- |
| `ipaddr` | The IP address of the endpoint. See [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) for more details. |
| `port` | The TCP/UDP port of the endpoint. |
| `rport` | The relay port of the endpoint. |
| `hop` | The hop count of the endpoint. |
| `addr` | A pointer to a `sockaddr_storage` object with the endpoint information.  |

### Exceptions

May throw a `std::invalid_argument` exception when the `addr` parameter is invalid.