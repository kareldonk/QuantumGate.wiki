Sets the reputation details for an IP address.

### Signature

```cpp
Result<> SetIPReputation(const IPReputation& ip_rep) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `ip_rep` | The IP reputation information. See [`QuantumGate::IPReputation`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPReputation) for more details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |