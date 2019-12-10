This callback function gets called by the QuantumGate instance to notify an [extender](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender) that the shut down procedure has been initiated for this extender. The extender should stop all activity and prepare for deinitialization **before** returning from this function.

### Declaration

```cpp
Callback<void(void)>;
```
