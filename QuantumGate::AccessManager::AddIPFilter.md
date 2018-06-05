Adds an IP filter to the instance. An IP filter can be used to allow or block a specific IP address or a range of IP addresses. Filters that allow an IP address through take precedence over those that block an IP address or a range of IP addresses.

### Signature

```cpp
const std::pair<Result, std::optional<IPFilterID>>
    AddIPFilter(const String& ip_cidr,
                const IPFilterType type) noexcept;

const std::pair<Result, std::optional<IPFilterID>>
    AddIPFilter(const String& ip, const String& mask,
                const IPFilterType type) noexcept;

const std::pair<Result, std::optional<IPFilterID>>
    AddIPFilter(const IPAddress& ip, const IPAddress& mask,
                const IPFilterType type) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `ip_cidr` | A [`QuantumGate::String`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) containing the IP address and mask in CIDR notation e.g. "192.168.1.0/24". |
| `ip` | A [`QuantumGate::String`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) or [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) containing the IP address. |
| `mask` | A [`QuantumGate::String`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) or [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) containing the IP mask. The mask may be in IP address notation ("255.255.255.0") or CIDR notation ("/24"). |
| `type` | The type of the filter. See [`QuantumGate::IPFilterType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for details. |

### Return values

Returns a `std::pair` containing a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::FailedInvalidArgument` | The operation failed because an invalid argument was passed through. |
| `QuantumGate::ResultCode::AddressInvalid` | The operation failed because the IP address is invalid. |
| `QuantumGate::ResultCode::AddressMaskInvalid` | The operation failed because the mask is invalid. |

The returned `std::pair` also optionally contains a [`QuantumGate::IPFilterID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) upon successful completion which can be used to later remove the filter.