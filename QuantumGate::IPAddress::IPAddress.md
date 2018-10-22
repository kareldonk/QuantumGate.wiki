Constructs a `QuantumGate::IPAddress` object. 

### Signature

```cpp
constexpr IPAddress() noexcept;
```
```cpp
explicit IPAddress(const WChar* ipaddr_str);
```
```cpp
explicit IPAddress(const String& ipaddr_str);
```
```cpp
explicit IPAddress(const sockaddr_storage* saddr);
```
```cpp
explicit IPAddress(const sockaddr* saddr);
```
```cpp
explicit constexpr IPAddress(const BinaryIPAddress& bin_ipaddr);
```

### Parameters

| Name | Description |
| --- | --- |
| `ipaddr_str` | The IP address in string format. |
| `saddr` | A pointer to a `sockaddr_storage` or `sockaddr` object.  |
| `bin_ipaddr` | A reference to a [`QuantumGate::BinaryIPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BinaryIPAddress) object.  |

### Exceptions

May throw a `std::invalid_argument` exception when any of the parameters are invalid.