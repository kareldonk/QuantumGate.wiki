Returns a collection of all IP subnet limits on the instance.

### Signature

```cpp
Result<Vector<IPSubnetLimit>> GetAllIPSubnetLimits() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result also contains a `QuantumGate::Vector` with a collection of `QuantumGate::IPSubnetLimit`s. See [`QuantumGate::Access::IPSubnetLimit`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::IPSubnetLimit) for more details.