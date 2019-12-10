Returns a pointer to the message data of the event.

### Signature

```cpp
const Buffer* GetMessageData() const noexcept;
```

### Return values

Returns a pointer to a [`QuantumGate::Buffer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer) object containing the message data for the event. **If there is no message data the pointer will be equal to `nullptr`.** 