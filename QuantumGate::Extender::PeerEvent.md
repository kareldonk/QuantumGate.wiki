`QuantumGate::Extender::PeerEvent` is a class that represents a peer event. Peer events are sent by a QuantumGate [local](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local) instance to its [extenders](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender) through their callback functions. In this way extenders are notified when peers connect to, or disconnect from, the instance, and when messages are received.

### Member functions

| Name | Description |
| --- | --- |
| `Constructor` | Constructs a `PeerEvent` object. `PeerEvent` objects are constructed by the QuantumGate instance and an extender can only move construct an object of needed. |
| `operator=` | Move assigns a value from another `PeerEvent`. |
| `operator bool` | Returns whether the object contains a valid peer event. |
| [`GetType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PeerEvent::GetType) | Returns the peer event type. |
| [`GetPeerLUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PeerEvent::GetPeerLUID) | Returns the Locally Unique Identifier of the peer causing the event. |
| [`GetPeerUUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PeerEvent::GetPeerUUID) | Returns the Universally Unique Identifier of the peer causing the event. |
| [`GetPeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PeerEvent::GetPeer) | Returns the peer causing the event. |
| [`GetMessageData`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender::PeerEvent::GetMessageData) | Returns a pointer to the message data of the event. |

