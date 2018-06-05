`QuantumGate::IPSubnetLimit` is a `struct` containing details about an IP subnet limit.

### Definition

```cpp
struct IPSubnetLimit
{
    IPAddressFamily AddressFamily{ IPAddressFamily::Unknown };
    String CIDRLeadingBits;
    SizeT MaximumConnections{ 0 };
};
```

### Member variables

| Name | Description |
| --- | --- |
| `AddressFamily` | The address family of the subnet limit. See [`QuantumGate::IPAddressFamily `](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `CIDRLeadingBits` | The CIDR leading bits of the subnet. |
| `MaximumConnections` | The maximum number of allowed connections. |