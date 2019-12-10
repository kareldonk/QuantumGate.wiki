Constructs a `QuantumGate::Extender` object. All constructors from derived classes should call the primary constructor (1)  during initialization.

### Signature

1) ```cpp
   Extender(const ExtenderUUID& uuid, const String& name) noexcept;
   ```
2) ```cpp
   Extender(Extender&&) noexcept;
   ```

### Parameters

| Name | Description |
| --- | --- |
| `uuid` | The Universally Unique Identifier of the extender. See [`QuantumGate::UUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID) for details. |
| `name` | The name of the extender. |
