Creates an IP address mask given the CIDR leading bits.

### Signature

```cpp
static constexpr const bool CreateMask(const IPAddress::Family af,
    UInt8 cidr_lbits, IPAddress& ipmask) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `af` | The address family. See [`QuantumGate::IPAddress::Family `](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `cidr_lbits` | The number of CIDR leading bits in the mask. |
| `ipmask` | A [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) object to store the mask in. |

### Return values

Returns `true` if the operation succeeded, otherwise `false`. Upon successful completion the mask will be stored in the `ipmask` parameter.