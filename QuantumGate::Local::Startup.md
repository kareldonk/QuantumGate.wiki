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

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

- `QuantumGate::ResultCode::Succeeded`
- `QuantumGate::ResultCode::Failed`
- `QuantumGate::ResultCode::FailedInvalidArgument`
- `QuantumGate::ResultCode::FailedListenerManagerStartup`
- `QuantumGate::ResultCode::FailedPeerManagerStartup`
- `QuantumGate::ResultCode::FailedRelayManagerStartup`
- `QuantumGate::ResultCode::FailedExtenderManagerStartup`
- `QuantumGate::ResultCode::FailedKeyGenerationManagerStartup`

### Example

```cpp
#include "QuantumGate.h"

int main()
{
    QuantumGate::StartupParameters params;
    params.UUID.Set(L"5a378a95-f00e-d9a0-532f-8d3a036117bf");
    params.RequireAuthentication = false;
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

    return 0;
}
```
