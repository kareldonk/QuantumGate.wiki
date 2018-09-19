Attempts to parse an IP address from a string.

### Signature

```cpp
static const bool TryParse(const String& ipaddr_str, IPAddress& ipaddr) noexcept;
```
```cpp
static const bool TryParse(const BinaryIPAddress& bin_ipaddr, IPAddress& ipaddr) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `ipaddr_str` | A [`QuantumGate::String`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) containing the IP address in string format. |
| `bin_ipaddr` | A [`QuantumGate::BinaryIPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BinaryIPAddress) containing the IP address. |
| `ipaddr` | The [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) object to store the parsed value in. |

### Return values

Returns `true` if the operation succeeded, otherwise `false`. Upon successful completion the parsed address will be stored in the `ipaddr` parameter.