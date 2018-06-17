This callback function gets called by a QuantumGate instance when a peer has been disconnected.

### Declaration

```cpp
Callback<void(const PeerLUID, const PeerUUID)>;
```

### Parameters

| Name | Description |
| --- | --- |
| `const PeerLUID` | The Locally Unique Identifier of the peer. |
| `const PeerUUID` | The Universally Unique Identifier of the peer. |