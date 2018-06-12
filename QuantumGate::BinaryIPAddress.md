`QuantumGate::BinaryIPAddress` is a `struct` containing details about an IP address.

### Definition

```cpp
struct BinaryIPAddress
{
    IPAddressFamily AddressFamily{ IPAddressFamily::Unknown };

    union
    {
        Byte Bytes[16];
        UInt16 UInt16s[8];
        UInt32 UInt32s[4];
        UInt64 UInt64s[2]{ 0, 0 };
};
```

### Member variables

| Name | Description |
| --- | --- |
| `AddressFamily` | The address family. See [`QuantumGate::IPAddressFamily `](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `Bytes` | The bytes making up the IP address. |
