Adds a message to the console.

### Signature

```cpp
static void AddMessage(const MessageType type, const StringView message, ...);
```

### Parameters

| Name | Description |
| --- | --- |
| `type` | The [`QuantumGate::Console::MessageType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) of the message. |
| `message` | The message to add including formatting of `...` arguments. Uses the same format specifiers as [`std::printf`](http://en.cppreference.com/w/cpp/io/c/fprintf).|
| `...` | Arguments that should be substituted into the `message`. |


### Examples

```cpp
// Adds an error message to the console output
QuantumGate::Console::AddMessage(QuantumGate::Console::MessageType::Error,
    L"There was an error with code %u", 5u);
```
