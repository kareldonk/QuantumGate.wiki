## Member Functions

### Local::Startup

Use this function to start the QuantumGate local instance.

#### Signature

```cpp
const Result Startup(const StartupParameters& params) noexcept;
```

#### Parameters

| Name | Description |
| --- | --- |
| `params` | Startup parameters. See `StartupParameters` for details. |

#### Return values

Returns a `Quantumgate::Result` object with the following `ResultCode`s:

- `ResultCode::Succeeded`
- `ResultCode::Failed`
- `ResultCode::FailedInvalidArgument`

***

### Local::Shutdown

Use this function to shut down the QuantumGate local instance.

#### Signature

```cpp
const Result Startup(const StartupParameters& params) noexcept;
```

#### Parameters

| Name | Description |
| --- | --- |
| `params` | Startup parameters. See `StartupParameters` for details. |

#### Return values

Returns a `Quantumgate::Result` object with the following `ResultCode`s:

- `ResultCode::Succeeded`
- `ResultCode::Failed`
- `ResultCode::FailedInvalidArgument`