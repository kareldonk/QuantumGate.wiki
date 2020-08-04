Gets a [`QuantumGate::Peer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer) object representing a (connected) peer on the local instance. Use the [`QueryPeers()`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::QueryPeers) member function to get the peers connected to the local instance.

### Signature

```cpp
Result<Peer> GetPeer(const PeerLUID pluid) const noexcept;
```

For more information about the parameters and return values of this function see [`QuantumGate::Local::GetPeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetPeer).