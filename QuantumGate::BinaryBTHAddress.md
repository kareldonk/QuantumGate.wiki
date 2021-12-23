`QuantumGate::BinaryBTHAddress` is a `struct` containing details about a Bluetooth address.

### Definition

```cpp
struct BinaryBTHAddress
{
    BinaryBTHAddress::Family AddressFamily{ BinaryBTHAddress::Family::Unspecified};
    union
    {
        Byte Bytes[8];
        UInt64 UInt64s{ 0 };
    }
};
```

### Member variables

| Name | Description |
| --- | --- |
| `AddressFamily` | The address family. See [`QuantumGate::BTHAddress::Family `](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `Bytes` | The bytes making up the Bluetooth address. |

### Member functions

| Name | Description |
| --- | --- |
| `Clear` | Clears the contents and restores the default values. |
| `operator=` | Assigns a value from another `BinaryBTHAddress`. |
| `operator==`, `operator!=` | Compares the `BinaryBTHAddress` to another. |
