Gets a [`QuantumGate::Peer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer) object representing  the peer causing the event. Using this function instead of the [`QuantumGate::Extender::GetPeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetPeer) function can give better performance.

### Signature

```cpp
Result<Peer> GetPeer() const noexcept;
```

### Return values

For more information about the return values of this function see [`QuantumGate::Local::GetPeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetPeer).