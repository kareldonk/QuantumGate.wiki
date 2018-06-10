Gets the peer UUID of the local instance. The peer UUID of an instance can only be retrieved when the instance is running.

### Signature

```cpp
Result<PeerUUID> GetUUID() const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) indicating whether the operation was successful and containing a `QuantumGate::PeerUUID` when successful. The following `Result`s are possible:

- `QuantumGate::ResultCode::Succeeded`
- `QuantumGate::ResultCode::FailedNotRunning`

