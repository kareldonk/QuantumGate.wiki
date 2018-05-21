`QuantumGate::Local` is a class that represents a local instance of QuantumGate. You can see it as the local node in a network of many connected nodes. This class allows you to configure and manage the local QuantumGate node in the network.

### Member functions

| Name | Description |
| --- | --- |
| Constructor | Constructs a `QuantumGate::Local` object. |
|`GetVersion` | |
|`GetProtocolVersion` | |
|`GetLocalUUID` | |
|`GetEnvironment` | |
| [`Startup`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Startup) | Starts the instance of QuantumGate. |
| `Shutdown` | Shuts down the instance of QuantumGate. |
|`IsRunning` | |
| ####Security||
|`EnableListeners` | |
|`DisableListeners` | |
|`AreListenersEnabled` | |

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