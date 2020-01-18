Callback functions are used within QuantumGate to asynchronously notify you of certain events taking place on an instance. You can usually pass them into an instance as a parameter to another function call.

The basic type of a callback function is [`QuantumGate::Callback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Callback). The signature of the function is specified as a template parameter. 

Certain often used callback function types are declared with `using` statements to make them easier to handle as parameters and to make the code more readable. These callback function types are listed below.

### General

| Type |
| --- |
| [`QuantumGate::ConnectCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::ConnectCallback) |
| [`QuantumGate::DisconnectCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::DisconnectCallback) |
| [`QuantumGate::SendCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::SendCallback)|

### Extender

| Type |
| --- | 
| [`QuantumGate::Extender::StartupCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::StartupCallback) |
| [`QuantumGate::Extender::PostStartupCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PostStartupCallback) |
| [`QuantumGate::Extender::PreShutdownCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PreShutdownCallback) |
| [`QuantumGate::Extender::ShutdownCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::ShutdownCallback) |
| [`QuantumGate::Extender::PeerEventCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PeerEventCallback) |
| [`QuantumGate::Extender::PeerMessageCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PeerMessageCallback) | Represents a buffer of data. |

