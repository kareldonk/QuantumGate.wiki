`QuantumGate::Callback` is a class that represents a callback function.

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Callback::Callback) | Constructs an `Callback` object. |
| `operator=` | Move assigns a value from another `Callback`. |
| `operator()` | Invokes the callback function. |
| `operator bool` | Returns whether the object contains a callback function and is invocable. |
| [`Clear`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Callback::Clear) | Clears the callback function. |

### Helper functions

| Name | Description |
| --- | --- |
| [`MakeCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::MakeCallback) | Makes a callback function object. |