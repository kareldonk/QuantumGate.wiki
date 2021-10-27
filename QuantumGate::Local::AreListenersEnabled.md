Returns whether the specified listeners are enabled for the instance.

### Signature

```cpp
bool AreListenersEnabled(const ListenerType type) const noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `type` | The listener type to check for. See [`QuantumGate::Local::ListenerType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for details. |

### Return values

Returns `true` if the specified listeners are enabled and `false` if not.
