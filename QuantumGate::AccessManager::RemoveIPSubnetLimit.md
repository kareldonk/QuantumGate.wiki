Removes an IP subnet limit from the instance.

### Signature

```cpp
const Result RemoveIPSubnetLimit(const IPAddressFamily af,
                                 const String& cidr_lbits) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `af` | The address family for which to remove the subnet limit. See [`QuantumGate::IPAddressFamily`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `cidr_lbits` | The CIDR leading bits of the subnet. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::FailedInvalidArgument` | The operation failed because an invalid argument was passed through. |
