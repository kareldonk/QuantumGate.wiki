Initiates a connection to a peer on the network.

### Signature

```cpp
const std::pair<Result, std::optional<PeerLUID>>
   ConnectTo(const IPEndPoint& endpoint,
             ConnectCallback&& connect_func = nullptr,
             DisconnectCallback&& disconnect_func = nullptr) noexcept;
```

```cpp
const std::pair<Result, std::optional<PeerLUID>>
   ConnectTo(const IPEndPoint& endpoint,
             const UInt8 relay_hops,						  
             const std::optional<PeerLUID>& via_peer = std::nullopt,
             ConnectCallback&& connect_func = nullptr,
             DisconnectCallback&& disconnect_func = nullptr) noexcept;
```

For more information on the parameters and return values, see [`QuantumGate::Local::ConnectTo`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::ConnectTo).