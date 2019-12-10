Initiates disconnection from a peer on the network. 

### Signature

1) ```cpp
   Result<> DisconnectFrom(const PeerLUID pluid) noexcept;
   ```
2) ```cpp
   Result<> DisconnectFrom(const PeerLUID pluid,
                           DisconnectCallback&& function) noexcept;
   ```
3) ```cpp
   Result<> DisconnectFrom(Peer& peer) noexcept;
   ```
4) ```cpp
   Result<> DisconnectFrom(Peer& peer,
                           DisconnectCallback&& function) noexcept;
   ```

For more information on the parameters and return values, see [`QuantumGate::Local::DisconnectFrom`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::DisconnectFrom).