Returns a collection of all IP filters on the instance.

### Signature

```cpp
Result<Vector<IPFilter>> GetAllIPFilters() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result also contains a `QuantumGate::Vector` of `QuantumGate::Access::IPFilter`s. See [`QuantumGate::Access::IPFilter`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::IPFilter) for more details.