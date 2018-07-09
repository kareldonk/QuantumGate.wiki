This callback function gets called after the QuantumGate instance has tried to establish a connection and was either successful or has failed.

### Declaration

```cpp
Callback<void(PeerLUID, Result<ConnectDetails>)>;
```

### Parameters

| Type | Description |
| --- | --- |
| `PeerLUID` | The Locally Unique Identifier of the peer. |
| `Result<ConnectDetails>` | Indicates whether the connection was successfully made, and if so, contains a [`ConnectDetails`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ConnectDetails) object with details about the connection. |