Gets details about Bluetooth devices that are connected to the system, or are nearby and discoverable.

### Signature

```cpp
Result<Vector<BluetoothDevice>> GetBluetoothDevices() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result also contains a `QuantumGate::Vector` containing [`QuantumGate::Local::Environment::BluetoothDevice`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::BluetoothDevice) objects with details about the Bluetooth devices.