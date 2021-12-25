Gets details about the network addresses for the local instance.

### Signature

```cpp
Result<Vector<AddressDetails>> GetAddresses() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result also contains a `QuantumGate::Vector` containing [`QuantumGate::Local::Environment::AddressDetails`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Environment::AddressDetails) objects with details about the addresses.