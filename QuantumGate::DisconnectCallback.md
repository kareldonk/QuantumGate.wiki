This callback function gets called by a QuantumGate instance when a peer has been disconnected.

### Signature

```cpp
Callback<void(const PeerLUID pluid, const PeerUUID puuid)>;
```

### Parameters

| Name | Description |
| --- | --- |
| `pluid` | The Locally Unique Identifier of the peer. |
| `puuid` | The Universally Unique Identifier of the peer. |