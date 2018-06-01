Gets details about the Ethernet interfaces on the system, including their IP- and MAC addresses.

### Signature

```cpp
const std::vector<EthernetInterface>& GetEthernetInterfaces() const noexcept;
```

### Return values

Returns a `std::vector` containing `QuantumGate::EthernetInterface` objects with details about the Ethernet interfaces on the system.
