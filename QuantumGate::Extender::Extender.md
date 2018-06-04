Constructs a `QuantumGate::Extender` object. All constructors from derived classes should call this constructor during initialization.

### Signature

```cpp
Extender(const ExtenderUUID& uuid, const String& name) noexcept;
```
### Parameters

| Name | Description |
| --- | --- |
| `uuid` | The Universally Unique Identifier of the extender. See [`QuantumGate::UUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID) for details. |
| `name` | The name of the extender. |
