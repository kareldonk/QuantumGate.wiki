Gets the QuantumGate protocol version.

### Signature

```cpp
std::pair<UInt, UInt> GetProtocolVersion() const noexcept;
```

### Return values

Returns a `std::pair` of `UInt` elements with:

- Major version number (first element)
- Minor version number (second element)