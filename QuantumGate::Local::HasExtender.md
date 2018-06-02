Returns whether the instance has a specific extender.

### Signature

```cpp
const bool HasExtender(const ExtenderUUID& extuuid) const noexcept;
```
### Parameters

| Name | Description |
| --- | --- |
| `extuuid` | The `ExtenderUUID` of the extender to check for. See [`QuantumGate::UUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID) for more details. |

### Return values

Returns `true` if the extender is present on the instance and `false` if not.
