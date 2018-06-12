Attempts to parse an IP address mask from a string.

### Signature

```cpp
static const bool TryParseMask(const IPAddressFamily af,
    const String& mask, IPAddress& ipaddr) noexcept;
```
```cpp
static const bool TryParseMask(const IPAddressFamily af,
    UInt8 cidr_lbits, IPAddress& ipaddr) noexcept;
```
```cpp
static const bool TryParseMask(const IPAddressFamily af,
    UInt8 cidr_lbits, BinaryIPAddress& bin_ipaddr) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `af` | The address family. See [`QuantumGate::IPAddressFamily `](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `mask` | A [`QuantumGate::String`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) containing the IP address mask in string format. The mask can either be in IP address format (e.g. `"255.255.0.0"`) or just the CIDR leading bits (e.g. `"/24"`). |
| `cidr_lbits` | The number of CIDR leading bits in the mask. |
| `ipaddr` | A [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) object to store the mask in. |
| `bin_ipaddr` | A [`QuantumGate::BinaryIPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BinaryIPAddress) object to store the mask in. |

### Return values

Returns `true` if the operation succeeded, otherwise `false`. Upon successful completion the mask will be stored in the `ipaddr` and `bin_ipaddr` parameters.