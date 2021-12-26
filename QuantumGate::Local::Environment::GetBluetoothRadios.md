Gets details about the Bluetooth radios on the system, including their Bluetooth addresses.

### Signature

```cpp
Result<Vector<BluetoothRadio>> GetBluetoothRadios() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result also contains a `QuantumGate::Vector` containing [`QuantumGate::Local::Environment::BluetoothRadio`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::BluetoothRadio) objects with details about the Bluetooth radios on the system.