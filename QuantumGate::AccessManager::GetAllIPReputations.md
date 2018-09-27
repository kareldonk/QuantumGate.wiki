Returns a collection of all IP reputations managed by the instance.

### Signature

```cpp
Result<Vector<IPReputation>> GetAllIPReputations() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result also contains a `QuantumGate::Vector` of `QuantumGate::IPReputation`s. See [`QuantumGate::IPReputation`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPReputation) for more details.