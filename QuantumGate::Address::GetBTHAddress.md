Returns a reference to the contained Bluetooth address. It is the responsibility of the caller to check first that the contained address is indeed a Bkluetooth address using the [`Address::GetType()`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address::GetType) member function.

### Signature

```cpp
constexpr const BTHAddress& GetBTHAddress() const noexcept;
```

### Return values

Returns a reference to the contained [`QuantumGate::BTHAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BTHAddress).