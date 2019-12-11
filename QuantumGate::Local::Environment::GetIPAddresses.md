Gets details about the IP addresses for the local instance.

### Signature

```cpp
Result<Vector<IPAddressDetails>> GetIPAddresses() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result also contains a `QuantumGate::Vector` containing [`QuantumGate::Local::Environment::IPAddressDetails`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Environment::IPAddressDetails) objects with details about the IP addresses.