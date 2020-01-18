`QuantumGate::Extender` is a class that represents a QuantumGate extender. You can view extenders as plugins that work on top of QuantumGate and extend its basic functionality.

While QuantumGate handles the basic tasks like connecting with peers on the network and handling communications, the extenders can provide higher level functionalities such as chat services, file sharing services, crypto-currencies and much more.

All extenders written for QuantumGate should derive from this class. A single instance of QuantumGate can run multiple extenders simultaneously. Extenders can be designed and distributed on their own, or they can be distributed along with other extenders in [QuantumGate Extender Modules](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Extender-Modules).

### Member functions

#### General

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::Extender) | Constructs a `QuantumGate::Extender` object. |
| [`GetUUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetUUID) | Gets the UUID of the extender. |
| [`GetName`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetName) | Gets the name of the extender. |
| [`GetLocalVersion`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetLocalVersion) | Gets the QuantumGate module version of the QuantumGate instance hosting the extender. |
| [`GetLocalProtocolVersion`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetLocalProtocolVersion) | Gets the QuantumGate protocol version of the QuantumGate instance hosting the extender. |
| [`GetLocalUUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetLocalUUID) | Gets the peer UUID of the local QuantumGate instance hosting the extender. |
| [`IsRunning`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::IsRunning) | Returns whether the extender is running. |

#### Peers

| Name | Description |
| --- | --- |
| [`ConnectTo`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::ConnectTo) | Initiates a connection to a peer on the network. |
| [`DisconnectFrom`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::DisconnectFrom) | Initiates disconnection from a peer on the network. |
| [`SendMessage`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::SendMessage) | Sends data to a peer on the network. |
| [`SendMessageTo`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::SendMessageTo) | Sends data to a peer on the network. |
| [`GetMaximumMessageDataSize`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetMaximumMessageDataSize) | Gets the maximum size of data that can be sent with a single call to the `SendMessageTo` function. |
| [`QueryPeers`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::QueryPeers) | Returns a collection of peers on the QuantumGate instance hosting the extender based on custom criteria. |
| [`GetPeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::GetPeer) | Returns a peer on the local instance. |


#### Callbacks

| Name | Description |
| --- | --- |
| [`SetStartupCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::SetStartupCallback) | Sets the startup callback function. |
| [`SetPostStartupCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::SetPostStartupCallback) | Sets the post-startup callback function. |
| [`SetPreShutdownCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::SetPreShutdownCallback) | Sets the pre-shutdown callback function. |
| [`SetShutdownCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::SetShutdownCallback) | Sets the shutdown callback function. |
| [`SetPeerEventCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::SetPeerEventCallback) | Sets the peer event callback function. |
| [`SetPeerMessageCallback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::SetPeerMessageCallback) | Sets the peer message callback function. |