This callback function gets called after the QuantumGate instance has tried to establish a connection and was either successful or has failed.

### Declaration

```cpp
Callback<void(const PeerLUID, const PeerUUID, const bool, const Int)>;
```

### Parameters

| Type | Description |
| --- | --- |
| `const PeerLUID` | The Locally Unique Identifier of the peer. |
| `const PeerUUID` | The Universally Unique Identifier of the peer. |
| `const bool` | Indicates whether the connection was successfully made (`true` if so). |
| `const Int` | The error code if there was an error (`0` if successful). |