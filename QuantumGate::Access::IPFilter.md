`QuantumGate::Access::IPFilter` is a `struct` containing details about an IP filter.

### Definition

```cpp
struct IPFilter
{
    IPFilterID ID{ 0 };
    IPFilterType Type{ IPFilterType::Blocked };
    IPAddress Address;
    IPAddress Mask;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `ID` | The ID of the filter. |
| `Type` | The type of the filter. See [`QuantumGate::Access::IPFilterType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `Address` | The IP address. |
| `Mask` | The address mask. |