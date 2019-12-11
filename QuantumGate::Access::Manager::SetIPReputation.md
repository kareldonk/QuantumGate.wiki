Sets the reputation details for an IP address. If the reputation for the IP address is not (yet) being maintained by the local instance, it gets added. If the local instance was already maintaining the reputation of the IP address, the reputation gets updated. QuantumGate automatically adds IP addresses and maintains their reputation as soon as a peer connects to the local instance.

### Signature

```cpp
Result<> SetIPReputation(const IPReputation& ip_rep) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `ip_rep` | The IP reputation information. See [`QuantumGate::Access::IPReputation`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::IPReputation) for more details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |