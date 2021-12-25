Returns a reference to the contained IP address. It is the responsibility of the caller to check first that the contained address is indeed an IP address using the [`Address::GetType()`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::GetType) member function.

### Signature

```cpp
constexpr const IPAddress& GetIPAddress() const noexcept;
```

### Return values

Returns a reference to the contained [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress).