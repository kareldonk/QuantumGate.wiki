Returns a collection of all IP filters on the instance.

### Signature

```cpp
const std::pair<Result, std::optional<std::vector<IPFilter>>>
    GetAllIPFilters() const noexcept;
```

### Return values

Returns a `std::pair` containing a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the `std::pair` also contains an optional `std::vector` of `QuantumGate::IPFilter`s. See [`QuantumGate::IPFilter`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPFilter) for more details.