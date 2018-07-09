This callback function gets called by a QuantumGate instance when a peer has been disconnected.

### Declaration

```cpp
Callback<void(PeerLUID, PeerUUID)>;
```

### Parameters

| Name | Description |
| --- | --- |
| `PeerLUID` | The Locally Unique Identifier of the peer. |
| `PeerUUID` | The Universally Unique Identifier of the peer. |