`QuantumGate::EthernetInterface` is a `struct` containing details about an Ethernet interface.

### Definition

```cpp
struct EthernetInterface
{
    String Name;
    String Description;
    String MACAddress;
    bool Operational{ false };
    std::vector<IPAddress> IPAdresses;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `Name` | The name of the interface. |
| `Description` | A description of the interface. |
| `MACAddress` | The MAC address of the interface. |
| `Operational` | Indicates whether the interface is operational or not. |
| `IPAdresses` | A collection of IP addresses assigned to the interface. |