Use this function to start the QuantumGate local instance.

### Signature

```cpp
const Result Startup(const StartupParameters& params) noexcept;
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
- `QuantumGate::ResultCode::FailedListenerManagerStartup`
- `QuantumGate::ResultCode::FailedPeerManagerStartup`
- `QuantumGate::ResultCode::FailedRelayManagerStartup`
- `QuantumGate::ResultCode::FailedExtenderManagerStartup`
- `QuantumGate::ResultCode::FailedKeyGenerationManagerStartup`

