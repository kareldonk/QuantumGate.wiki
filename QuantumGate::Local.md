`QuantumGate::Local` is a class that represents a local instance of QuantumGate. You can see it as the local node in a network of many connected peers. This class allows you to configure and manage the local node in the QuantumGate network.

### Member functions

#### General

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Local) | Constructs a `QuantumGate::Local` object. |
| [`GetVersion`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetVersion) | Gets the QuantumGate module version. |
| [`GetVersionString`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetVersionString) | Gets the QuantumGate module version in string format. |
| [`GetProtocolVersion`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetProtocolVersion) | Gets the QuantumGate protocol version. |
| [`GetProtocolVersionString`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetProtocolVersionString) | Gets the QuantumGate protocol version in string format. |
| [`GetUUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetUUID) | Gets the peer UUID of the local node. |
| [`GetEnvironment`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetEnvironment) | Gets details about the local environment. |
| [`FreeUnusedMemory`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::FreeUnusedMemory) | Releases unused memory from the memory pools used by the instance. |

#### Control

| Name | Description |
| --- | --- |
| [`Startup`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Startup) | Starts the instance of QuantumGate. |
| [`Shutdown`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Shutdown) | Shuts down the instance of QuantumGate. |
| [`IsRunning`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::IsRunning) | Returns whether the instance is running. |
| [`EnableListeners`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::EnableListeners) | Enables and starts the listeners for the instance. |
| [`DisableListeners`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::DisableListeners) | Shuts down and disables the listeners for the instance. |
| [`AreListenersEnabled`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::AreListenersEnabled) | Returns whether the listeners are enabled for the instance. |
| [`EnableExtenders`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::EnableExtenders) | Enables and starts the extenders for the instance. |
| [`DisableExtenders`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::DisableExtenders) | Shuts down and disables the extenders for the instance. |
| [`AreExtendersEnabled`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::AreExtendersEnabled) | Returns whether extenders are enabled for the instance. |
| [`EnableRelays`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::EnableRelays) | Enables relayed connections for the instance. |
| [`DisableRelays`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::DisableRelays) | Disables relayed connections for the instance. |
| [`AreRelaysEnabled`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::AreRelaysEnabled) | Returns whether relayed connections are enabled for the instance. |

#### Extenders

| Name | Description |
| --- | --- |
| [`AddExtender`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::AddExtender) | Adds an extender to the instance. |
| [`RemoveExtender`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::RemoveExtender) | Removes an extender from the instance. |
| [`AddExtenderModule`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::AddExtenderModule) | Adds an extender module to the instance with all its extenders. |
| [`RemoveExtenderModule`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::RemoveExtenderModule) | Removes an extender module from the instance with all its extenders. |
| [`HasExtender`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::HasExtender) | Returns whether the instance has a specific extender. |
| [`GetExtender`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetExtender) | Returns a pointer to an extender in the instance. |

#### Peers

| Name | Description |
| --- | --- |
| [`ConnectTo`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::ConnectTo) | Initiates a connection to a peer on the network. |
| [`DisconnectFrom`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::DisconnectFrom) | Initiates disconnection from a peer on the network. |
| [`QueryPeers`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::QueryPeers) | Returns a collection of peers on the instance based on custom criteria. |
| [`GetPeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetPeer) | Returns a peer on the local instance. |

#### Access and Security

| Name | Description |
| --- | --- |
| [`GetAccessManager`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetAccessManager) | Returns a reference to the Access Manager for the instance. |
| [`SetSecurityLevel`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::SetSecurityLevel) | Sets the security level for the instance. |
| [`GetSecurityLevel`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetSecurityLevel) | Returns the current security level for the instance. |
| [`GetSecurityParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetSecurityParameters) | Returns the current security parameters for the instance. |