Creates a random UUID.

### Signature

```cpp
static std::tuple<bool, UUID, std::optional<PeerKeys>>
    Create(const UUIDType type, const UUIDSignAlgorithm salg) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `type` | The type of UUID to create. See [`QuantumGate::UUIDType `](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for details. |
| `salg` | The digital signature algorithm to use. See [`QuantumGate::UUIDSignAlgorithm `](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for details. This parameter is only relevant when the `type` is `QuantumGate::UUIDType::Peer`. |

### Return values

Returns a `std::tuple` containing a `bool` value indicating whether or not the operation was successful (`true` if so), the created `QuantumGate::UUID` and optionally (when the UUID type is `QuantumGate::UUIDType::Peer`) a [`QuantumGate::PeerKeys`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerKeys) object containing a public/private key-pair matching the UUID.

### Example

```cpp
auto [success, uuid, keys] =
    QuantumGate::UUID::Create(QuantumGate::UUIDType::Peer,
        QuantumGate::UUIDSignAlgorithm::EDDSA_ED25519);
if (success)
{
    std::cout << "Created peer UUID " << uuid << "\r\n";
}
else
{
    std::cout << "Failed to create peer UUID\r\n";
}
```