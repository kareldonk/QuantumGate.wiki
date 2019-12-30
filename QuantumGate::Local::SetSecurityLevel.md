Sets the security level for the instance. See [Security Levels](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Security-Levels) for more details on QuantumGate security levels.

### Signature

```cpp
Result<> SetSecurityLevel(const SecurityLevel level,
    const std::optional<SecurityParameters>& params = std::nullopt) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `level` | The `QuantumGate::SecurityLevel` to set for the instance. See [QuantumGate Types](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for more details. |
| `params` | The optional [`QuantumGate::SecurityParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::SecurityParameters) to set for the instance when the `level` parameter is `QuantumGate::SecurityLevel::Custom`. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::InvalidArgument` | The operation failed because invalid arguments were passed in for the function. |
