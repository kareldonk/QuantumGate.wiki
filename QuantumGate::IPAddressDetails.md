`QuantumGate::IPAddressDetails` is a `struct` containing details about an IP address.

### Definition

```cpp
struct IPAddressDetails
{
    IPAddress IPAddress;
    bool BoundToLocalEthernetInterface{ false };
    std::optional<PublicIPAddressDetails> PublicDetails;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `IPAddress` | The IP address. |
| `BoundToLocalEthernetInterface` | Indicates whether the IP address is bound to an interface on the local host. |
| `PublicDetails` | Optionally includes details about IP addresses used by the local instance that are publicly visible to peers. See [`QuantumGate::PublicIPAddressDetails`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PublicIPAddressDetails) for more information. |