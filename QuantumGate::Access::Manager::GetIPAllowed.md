Checks whether or not an IP address is allowed to connect to the instance. Whether or not an IP address is allowed or not depends on a few things, such as the configured IP Filters and IP Subnet Limits, or the IP reputation.

### Signature

1) ```cpp
   Result<bool> GetIPAllowed(const WChar* ip_str, const CheckType check) const noexcept;
   ```
2) ```cpp
   Result<bool> GetIPAllowed(const String& ip_str, const CheckType check) const noexcept;
   ```
3) ```cpp
   Result<bool> GetIPAllowed(const IPAddress& ip, const CheckType check) const noexcept;
   ```

### Parameters

| Name | Description |
| --- | --- |
| `ip_str` | A [`QuantumGate::String`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) or pointer to [`QuantumGate::WChar`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) string containing the IP address to check for. |
| `ip` | A [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) containing the IP address to check for. |
| `check` | The type of access check to perform. See [`QuantumGate::Access::CheckType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::AddressInvalid` | The operation failed because the IP address is invalid. |
| `QuantumGate::ResultCode::InvalidArgument` | The operation failed because an invalid argument was passed into the function. |

Upon successful completion the result will contain a `bool` value indicating whether the IP address is allowed (`true`) or not (`false`).