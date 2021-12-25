Returns a reference to the contained IP endpoint. It is the responsibility of the caller to check first that the contained endpoint is indeed an IP endpoint using the [`Endpoint::GetType()`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Endpoint::GetType) member function.

### Signature

```cpp
constexpr const IPEndpoint& GetIPEndpoint() const noexcept;
```

### Return values

Returns a reference to the contained [`QuantumGate::IPEndpoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPEndpoint).