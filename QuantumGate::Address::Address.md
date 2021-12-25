Constructs a `QuantumGate::Address` object. 

### Signature

```cpp
constexpr Address() noexcept;
```
```cpp
template<typename T> requires (std::is_same_v<std::decay_t<T>, QuantumGate::IPAddress> ||
                               std::is_same_v<std::decay_t<T>, QuantumGate::BTHAddress>)
constexpr Address(T&& addr) noexcept;
```
```cpp
constexpr Address(const QuantumGate::Endpoint& ep) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `addr` | A reference to a [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) or [`QuantumGate::BTHAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BTHAddress) object. |
| `ep` | A reference to a [`QuantumGate::Endpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint) object.  |

### Exceptions

None.