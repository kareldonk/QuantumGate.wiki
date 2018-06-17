This callback function gets called by the QuantumGate instance to notify an [extender](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender) of a peer event.

### Signature

```cpp
Callback<void(PeerEvent&& event)>;
```

### Parameters

| Name | Description |
| --- | --- |
| `event` | A [`QuantumGate::PeerEvent`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerEvent) object containing details about the event. |
