This callback function gets called by the QuantumGate instance to notify an [extender](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender) of the fact that the startup procedure for this extender has been completed successfully and the extender can now interact with the instance.

### Declaration

```cpp
Callback<void(void)>;
```
