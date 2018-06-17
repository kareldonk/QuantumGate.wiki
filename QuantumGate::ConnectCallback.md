This callback function gets called after the QuantumGate instance has tried to establish a connection and was either successful or has failed.

### Signature

```cpp
Callback<void(const PeerLUID pluid, const PeerUUID puuid,
    const bool success, const Int error_code)>;
```

### Parameters

| Name | Description |
| --- | --- |
| `pluid` | The Locally Unique Identifier of the peer. |
| `puuid` | The Universally Unique Identifier of the peer. |
| `success` | Indicates whether the connection was successfully made (`true` if so). |
| `error_code` | The error code if there was an error (`0` if successful). |