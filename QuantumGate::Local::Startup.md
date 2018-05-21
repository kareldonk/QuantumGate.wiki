Use this function to start the QuantumGate local instance.

### Signature

```cpp
const Result Startup(const StartupParameters& params) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `params` | Startup parameters. See `StartupParameters` for details. |

### Return values

Returns a `Quantumgate::Result` object equal to one of the following `ResultCode`s:

- `ResultCode::Succeeded`
- `ResultCode::Failed`
- `ResultCode::FailedInvalidArgument`

### Example

```cpp
QuantumGate::StartupParameters params;
params.UUID.Set(L"5a378a95-f00e-d9a0-532f-8d3a036117bf");
params.EnableListeners = true;
params.EnableExtenders = true;
params.ListenerPorts = { 9000 };

QuantumGate::Local qg;
if (qg.Startup(params) == QuantumGate::ResultCode::Succeeded)
{
   // Success
}
else 
{
   // Failed
}
```


