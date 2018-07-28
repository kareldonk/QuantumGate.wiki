`QuantumGate::PeerKeys` is a `struct` that contains a public and private key-pair for a peer.

### Definition

```cpp
struct PeerKeys
{
    ProtectedBuffer PrivateKey;
    ProtectedBuffer PublicKey;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `PrivateKey` | The private key. |
| `PublicKey` | The public key. |