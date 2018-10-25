Checks whether the IP address is in the public address space. An address is considered to be in the public address apce if it's not [IsLocal()](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsLocal), not [IsReserved()](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsReserved) and not [IsMulticast()](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress::IsMulticast).

### Signature

```cpp
constexpr const bool IsPublic() const noexcept;
```

### Return values

Returns `true` if the IP address is in the public address space, otherwise `false`.