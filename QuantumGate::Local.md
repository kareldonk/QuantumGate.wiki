`QuantumGate::Local` is a class that represents a local instance of QuantumGate. You can see it as the local node in a network of many connected nodes. This class allows you to configure and manage the local QuantumGate node in the network.

### Member functions

| Name | Description |
| --- | --- |
| Constructor | Constructs a `QuantumGate::Local` object. |
|`GetVersion` | Gets the QuantumGate module version. |
|`GetProtocolVersion` | Gets the QuantumGate protocol version. |
|`GetLocalUUID` | Gets the UUID of the local node. |
|`GetEnvironment` | Gets details about the local environment. |
| [`Startup`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Startup) | Starts the instance of QuantumGate. |
| `Shutdown` | Shuts down the instance of QuantumGate. |
|`IsRunning` | Returns whether the instance is running. |
|`EnableListeners` | Enables and starts the listeners for the instance. |
|`DisableListeners` | Shuts down and disables the listeners for the instance. |
|`AreListenersEnabled` | Returns whether the listeners are enabled for the instance. |
|`EnableExtenders` | |
|`DisableExtenders` | |
|`AreExtendersEnabled` | |
|`EnableRelays` | |
|`DisableRelays` | |
|`AreRelaysEnabled` | |
|`AddExtender` | |
|`RemoveExtender` | |
|`AddExtenderModule` | |
|`RemoveExtenderModule` | |
|`HasExtender` | |
|`GetExtender` | |
|`ConnectTo` | |
|`DisconnectFrom` | |
|`QueryPeers` | |
|`GetPeerDetails` | |
|`GetAccessManager` | |
|`SetSecurityLevel` | |
|`GetSecurityLevel` | |
|`GetSecurityParameters` | |