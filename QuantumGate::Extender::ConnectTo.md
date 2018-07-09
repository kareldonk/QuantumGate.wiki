Initiates a connection to a peer on the network.

### Signature

1) ```cpp
    Result<std::pair<PeerLUID, bool>>
        ConnectTo(ConnectParameters&& params,
            ConnectCallback&& function) noexcept;
   ```
2) ```cpp
    Result<ConnectDetails> ConnectTo(ConnectParameters&& params) noexcept;
   ```

For more information on the parameters and return values, see [`QuantumGate::Local::ConnectTo`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::ConnectTo).