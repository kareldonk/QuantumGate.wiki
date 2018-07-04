Gets the user name that the QuantumGate local instance is running under.

### Signature

```cpp
const String& GetUsername() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result also contains a `QuantumGate::String` with the user name.