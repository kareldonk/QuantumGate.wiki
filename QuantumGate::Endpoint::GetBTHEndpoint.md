Returns a reference to the contained Bluetooth endpoint. It is the responsibility of the caller to check first that the contained endpoint is indeed a Bluetooth endpoint using the [`Endpoint::GetType()`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetType) member function.

### Signature

```cpp
constexpr const BTHEndpoint& GetBTHEndpoint() const noexcept;
```

### Return values

Returns a reference to the contained [`QuantumGate::BTHEndpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BTHEndpoint).