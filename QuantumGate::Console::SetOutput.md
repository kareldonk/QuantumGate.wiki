Sets the output for the console.

### Signature

```cpp
static void SetOutput(const std::shared_ptr<Output>& output) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `output` | A reference to a `std::shared_ptr` of an object derived from [`QuantumGate::Console::Output`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Console) that will accept the console messages being sent to it. If this parameter is `nullptr` the console output is disabled. |

### Examples

```cpp
// Sets output to an instance of QuantumGate::Console::WindowOutput
QuantumGate::Console::SetOutput(
    std::make_shared<QuantumGate::Console::WindowOutput>());
```
```cpp
// Sets output to an instance of QuantumGate::Console::TerminalOutput
QuantumGate::Console::SetOutput(
    std::make_shared<QuantumGate::Console::TerminalOutput>());
```
