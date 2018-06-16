Adds a message to the console.

### Signature

```cpp
static void AddMessage(const ConsoleMessageType type, const StringView message, ...);
```

### Parameters

| Name | Description |
| --- | --- |
| `type` | The [`QuantumGate::ConsoleMessageType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) of the message. |
| `message` | The message to add including formatting of `...` arguments. |
| `...` | Arguments that should be substituted into the `message`. |


### Examples

```cpp
// Adds an error message to the console output
QuantumGate::Console::AddMessage(QuantumGate::ConsoleMessageType::Error,
    L"There was an error with code %u", 5u);
```
