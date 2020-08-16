Returns whether or not a peer is allowed to connect to the instance.

### Signature

```cpp
Result<bool> GetPeerAllowed(const PeerUUID& puuid) const noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `puuid` | The Universally Unique Identifier of the peer. See [`QuantumGate::UUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID) for more details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |

Upon successful completion the result contains a `bool` value equal to `true` indicating that the peer is allowed, or `false` indicating that the peer is not allowed.
