This callback function gets called by the QuantumGate instance to notify an [extender](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender) of a peer event.

### Declaration

```cpp
Callback<void(PeerEvent&&)>;
```

### Parameters

| Type | Description |
| --- | --- |
| `PeerEvent&&` | A [`QuantumGate::Extender::PeerEvent`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PeerEvent) object containing details about the event. |

### Thread safety

Note that it's possible for a QuantumGate instance to invoke this callback function simultaneously from multiple threads. Therefore if you access shared resources (memory, variables, files, etc.) from within this callback function, make sure that you build in the necessary synchronization (using mutexes etc.).