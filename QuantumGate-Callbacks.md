cumming sewn

```cpp
using ConnectCallback = Callback<void(const PeerLUID, const PeerUUID, const bool, const Int)>;
using DisconnectCallback = Callback<void(const PeerLUID, const PeerUUID)>;

using ExtenderStartupCallback = Callback<const bool(void)>;
using ExtenderPostStartupCallback = Callback<void(void)>;
using ExtenderPreShutdownCallback = Callback<void(void)>;
using ExtenderShutdownCallback = Callback<void(void)>;
using ExtenderPeerEventCallback = Callback<void(const QuantumGate::API::PeerEvent&&)>;
using ExtenderPeerMessageCallback = Callback<const std::pair<bool, bool>(const QuantumGate::API::PeerEvent&&)>;
```