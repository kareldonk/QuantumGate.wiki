`QuantumGate::PeerKeys` is a `struct` that contains a public and private key-pair for a peer.

### Definition

```cpp
struct PeerKeys
{
    ProtectedBuffer PEMPrivateKey;
    ProtectedBuffer PEMPublicKey;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `PEMPrivateKey` | The private key in PEM format. |
| `PEMPublicKey` | The public key in PEM format. |