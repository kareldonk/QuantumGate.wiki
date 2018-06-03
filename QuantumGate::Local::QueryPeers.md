Returns a collection of peers on the instance based on custom criteria.

### Signature

```cpp
const std::pair<Result, std::optional<std::vector<PeerLUID>>>
    QueryPeers(const PeerQueryParameters& params) const noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `params` | A `QuantumGate::PeerQueryParameters` object with query details. See [`QuantumGate::PeerQueryParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerQueryParameters) for more details. |

### Return values

Returns a `std::pair` object containing a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object and optionally (upon successful completion) a `std::vector` collection containing the `QuantumGate::PeerLUID`s of peers that match the query parameters. The `QuantumGate::Result` object can contain one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::FailedNotRunning` | The operation failed because the instance isn't running. |