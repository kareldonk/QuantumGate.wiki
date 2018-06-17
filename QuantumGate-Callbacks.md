Callback functions are used within QuantumGate to asynchronously notify you of certain events taking place on an instance. You can usually pass them into an instance as a parameter to another function call.

The basic type of a callback function is [`QuantumGate::Callback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Callback). The signature of the function is specified as a template parameter. 

Certain often used callback function types are declared with `using` statements to make them easier to handle as parameters and to make the code more readable. These callback function types are listed below.

### General

| Type |
| --- |
| [`QuantumGate::ConnectCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ConnectCallback) |
| [`QuantumGate::DisconnectCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::DisconnectCallback) |

### Extender

| Type |
| --- | 
| [`QuantumGate::ExtenderStartupCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ExtenderStartupCallback) |
| [`QuantumGate::ExtenderPostStartupCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ExtenderPostStartupCallback) |
| [`QuantumGate::ExtenderPreShutdownCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ExtenderPreShutdownCallback) |
| [`QuantumGate::ExtenderShutdownCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ExtenderShutdownCallback) |
| [`QuantumGate::ExtenderPeerEventCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ExtenderPeerEventCallback) |
| [`QuantumGate::ExtenderPeerMessageCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ExtenderPeerMessageCallback) | Represents a buffer of data. |

