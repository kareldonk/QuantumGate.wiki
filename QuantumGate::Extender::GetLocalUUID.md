Gets the peer UUID of the local QuantumGate instance hosting the extender.

### Signature

```cpp
const std::pair<Result, std::optional<PeerUUID>>
    GetLocalUUID() const noexcept;
```

### Return values

Returns a `std:pair` containing a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object and an optional [`QuantumGate::PeerUUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) containing the UUID of the local node upon successful completion. The `QuantumGate::Result` can be equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::ExtenderHasNoLocalInstance` | The operation failed because the extender hasn't been added to a QuantumGate instance. |