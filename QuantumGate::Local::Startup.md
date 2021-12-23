Use this function to start the QuantumGate local instance.

### Signature

```cpp
Result<> Startup(const StartupParameters& params) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `params` | Startup parameters. See [`QuantumGate::StartupParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::StartupParameters) for details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

- `QuantumGate::ResultCode::Succeeded`
- `QuantumGate::ResultCode::Failed`
- `QuantumGate::ResultCode::FailedInvalidArgument`
- `QuantumGate::ResultCode::FailedTCPListenerManagerStartup`
- `QuantumGate::ResultCode::FailedPeerManagerStartup`
- `QuantumGate::ResultCode::FailedRelayManagerStartup`
- `QuantumGate::ResultCode::FailedExtenderManagerStartup`
- `QuantumGate::ResultCode::FailedKeyGenerationManagerStartup`
- `QuantumGate::ResultCode::FailedUDPConnectionManagerStartup`
- `QuantumGate::ResultCode::FailedUDPListenerManagerStartup`
- `QuantumGate::ResultCode::FailedBluetoothListenerManagerStartup`

