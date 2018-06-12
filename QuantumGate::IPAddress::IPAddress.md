Constructs a `QuantumGate::IPAddress` object. 

### Signature

```cpp
IPAddress() noexcept;
```
```cpp
IPAddress(const String& ip);
```
```cpp
IPAddress(const sockaddr_storage* saddr);
```
```cpp
IPAddress(const sockaddr* saddr);
```
```cpp
IPAddress(const BinaryIPAddress& baddr);
```

### Parameters

| Name | Description |
| --- | --- |
| `ip` | The IP address in string format. |
| `saddr` | A pointer to a `sockaddr_storage` or `sockaddr` object.  |
| `baddr` | A reference to a [`QuantumGate::BinaryIPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BinaryIPAddress) object.  |

### Exceptions

May throw a `std::invalid_argument` exception when any of the parameters are invalid.