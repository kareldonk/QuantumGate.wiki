Gets the QuantumGate protocol version of the QuantumGate instance hosting the extender. Call this function after the extender has been added to an instance.

### Signature

```cpp
const std::pair<Result, std::optional<std::pair<UInt, UInt>>>
    GetLocalProtocolVersion() const noexcept;
```

### Return values

Returns a `std:pair` containing a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object and an optional `std::pair` containing the version numbers. The `QuantumGate::Result` can be equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::ExtenderHasNoLocalInstance` | The operation failed because the extender hasn't been added to a QuantumGate instance. |

The returned version numbers in the optional `std::pair` are the same as [`QuantumGate::Local::GetProtocolVersion`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetProtocolVersion).