Returns a collection of peers on the local instance hosting the extender based on custom criteria.

### Signature

```cpp
Result<Vector<PeerLUID>>
    QueryPeers(const PeerQueryParameters& params) const noexcept;
```
```cpp
Result<> QueryPeers(const PeerQueryParameters& params,
    Vector<PeerLUID>& pluids) const noexcept;
```

For more information about the parameters and return values of this function see [`QuantumGate::Local::QueryPeers`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::QueryPeers).