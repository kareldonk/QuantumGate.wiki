Resets the reputation score for an IP address to the maximum positive value (`QuantumGate::Access::IPReputation::ScoreLimits::Maximum`). The local instance should already be maintaining the reputation of the given IP address or else the call will fail. You can use the [`SetIPReputation`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::SetIPReputation) function to add an IP address. QuantumGate automatically adds IP addresses and maintains their reputation as soon as a peer connects to the local instance.

### Signature

1) ```cpp
   Result<> ResetIPReputation(const WChar* ip_str) noexcept;
   ```
2) ```cpp
   Result<> ResetIPReputation(const String& ip_str) noexcept;
   ```
3) ```cpp
   Result<> ResetIPReputation(const IPAddress& ip) noexcept;
   ```

### Parameters

| Name | Description |
| --- | --- |
| `ip_str` | A [`QuantumGate::String`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) or pointer to [`QuantumGate::WChar`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) string containing the IP address for which to reset the reputation score. |
| `ip` | A [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) containing the IP address for which to reset the reputation score. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::AddressInvalid` | The operation failed because the IP address is invalid. |
| `QuantumGate::ResultCode::AddressNotFound` | The operation failed because the IP address was not found. |