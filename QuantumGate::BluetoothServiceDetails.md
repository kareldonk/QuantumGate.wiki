`QuantumGate::BluetoothServiceDetails` is a `struct` that contains details about the Bluetooth service that should be advertised by the QuantumGate local instance when listening for incoming Bluetooth connections.

### Definition

```cpp
struct BluetoothServiceDetails
{
    String Name;
    String Comment;
    GUID ID;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `Name` | The name of the Bluetooth service. |
| `Comment` | A description of the Bluetooth service. |
| `ID` | The ID associated with the Bluetooth service. |
