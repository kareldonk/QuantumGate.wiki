Disables the listeners for the instance. If the QuantumGate instance is running the listeners are shut down while the instance keeps running. When the listeners are disabled the instance won't be able to accept incoming connections. Existing connections are unaffected.

### Signature

```cpp
const Result DisableListeners() noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

- `QuantumGate::ResultCode::Succeeded`
- `QuantumGate::ResultCode::FailedNotRunning`

