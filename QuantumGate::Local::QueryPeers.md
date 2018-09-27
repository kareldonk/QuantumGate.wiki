Returns a collection of peers on the instance based on custom criteria.

### Signature

```cpp
Result<Vector<PeerLUID>>
    QueryPeers(const PeerQueryParameters& params) const noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `params` | A `QuantumGate::PeerQueryParameters` object with query details. See [`QuantumGate::PeerQueryParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerQueryParameters) for more details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object containing, upon successful completion, a `QuantumGate::Vector` collection of `QuantumGate::PeerLUID`s of the peers that match the query parameters. The `QuantumGate::Result` object will equal one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::NotRunning` | The operation failed because the instance isn't running. |