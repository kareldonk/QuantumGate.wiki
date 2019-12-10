Gets a `QuantumGate::Peer` object representing a (connected) peer on the local instance. 

### Signature

```cpp
Result<Peer> GetPeer(const PeerLUID pluid) const noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) indicating whether the operation was successful and containing a `QuantumGate::Peer` when successful. The following `Result`s are possible:

- `QuantumGate::ResultCode::Succeeded`
- `QuantumGate::ResultCode::NotRunning`
- `QuantumGate::ResultCode::PeerNotFound`
