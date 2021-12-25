Constructs a `QuantumGate::Endpoint` object. 

### Signature

```cpp
constexpr Endpoint() noexcept;
```
```cpp
template<typename T> requires (std::is_same_v<std::decay_t<T>, QuantumGate::IPEndpoint> ||
                               std::is_same_v<std::decay_t<T>, QuantumGate::BTHEndpoint>)
constexpr Endpoint(T&& endpoint) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `endpoint` | A reference to a [`QuantumGate::IPEndpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPEndpoint) or [`QuantumGate::BTHEndpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BTHEndpoint) object. |

### Exceptions

None.