Resets the reputation score for an IP address to the maximum positive value (`QuantumGate::IPReputation::ScoreLimits::Maximum`).

### Signature

```cpp
Result<> ResetIPReputation(const String& ip) noexcept;
```
```cpp
Result<> ResetIPReputation(const IPAddress& ip) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `ip` | A [`QuantumGate::String`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) or [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) containing the IP address for which to reset the reputation score. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::AddressInvalid` | The operation failed because the IP address is invalid. |
| `QuantumGate::ResultCode::AddressNotFound` | The operation failed because the IP address was not found. |