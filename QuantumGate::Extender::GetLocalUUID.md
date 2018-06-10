Gets the peer UUID of the local QuantumGate instance hosting the extender.

### Signature

```cpp
Result<PeerUUID> GetLocalUUID() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object containing, upon successful completion, a [`QuantumGate::PeerUUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) with the UUID of the local node. The `QuantumGate::Result` can be equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::ExtenderHasNoLocalInstance` | The operation failed because the extender hasn't been added to a QuantumGate instance. |