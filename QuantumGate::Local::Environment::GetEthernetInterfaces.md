Gets details about the Ethernet interfaces on the system, including their IP- and MAC addresses.

### Signature

```cpp
Result<Vector<EthernetInterface>> GetEthernetInterfaces() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result also contains a `QuantumGate::Vector` containing [`QuantumGate::Local::Environment::EthernetInterface`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Environment::EthernetInterface) objects with details about the Ethernet interfaces on the system.