This callback function gets called by the QuantumGate instance to notify an [extender](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender) to initialize and startup.

### Declaration

```cpp
Callback<const bool(void)>;
```

### Return values

The extender should return a `bool` value indicating whether or not it was successfully initialized (`true`) or not (`false`). If the extender failed to initialize, the QuantumGate instance will ignore it.