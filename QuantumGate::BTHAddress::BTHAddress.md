Constructs a `QuantumGate::BTHAddress` object. 

### Signature

```cpp
constexpr BTHAddress() noexcept;
```
```cpp
explicit BTHAddress(const WChar* addr_str);
```
```cpp
explicit BTHAddress(const String& addr_str);
```
```cpp
explicit BTHAddress(const sockaddr_storage* saddr);
```
```cpp
explicit BTHAddress(const sockaddr* saddr);
```
```cpp
constexpr BTHAddress(const BinaryBTHAddress& bin_addr);
```

### Parameters

| Name | Description |
| --- | --- |
| `addr_str` | The Bluetooth address in string format. |
| `saddr` | A pointer to a `sockaddr_storage` or `sockaddr` object.  |
| `bin_addr` | A reference to a [`QuantumGate::BinaryBTHAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BinaryBTHAddress) object.  |

### Exceptions

May throw a `std::invalid_argument` exception when any of the parameters are invalid.