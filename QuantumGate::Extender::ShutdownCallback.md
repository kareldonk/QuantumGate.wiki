This callback function gets called by the QuantumGate instance to notify an [extender](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender) that it has been shut down completely and should now deinitialize and free resources.

### Declaration

```cpp
Callback<void(void)>;
```
