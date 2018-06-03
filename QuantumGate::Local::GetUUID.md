Gets the peer UUID of the local instance. The peer UUID of an instance can only be retrieved when the instance is running.

### Signature

```cpp
const std::pair<Result, std::optional<PeerUUID>> GetUUID() const noexcept;
```

### Return values

Returns a `std::pair` with a `QuantumGate::Result` indicating whether the operation was successful and a `std::optional` containing the `QuantumGate::PeerUUID` when successful. The following `Result`s are possible:

- `QuantumGate::ResultCode::Succeeded`
- `QuantumGate::ResultCode::FailedNotRunning`

