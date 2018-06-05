Returns a collection of all IP subnet limits on the instance.

### Signature

```cpp
const std::pair<Result, std::optional<std::vector<IPSubnetLimit>>>
    GetAllIPSubnetLimits() const noexcept;
```

### Return values

Returns a `std::pair` containing a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the `std::pair` also contains an optional `std::vector` with a collection of `QuantumGate::IPSubnetLimit`s. See [`QuantumGate::IPSubnetLimit`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPSubnetLimit) for more details.