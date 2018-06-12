Below is a listing of the types used in the QuantumGate API.

## Classes

| Name | Description |
| --- | --- |
| [`QuantumGate::AccessManager`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::AccessManager) | Represents the Access Manager through which various access settings of a QuantumGate instance can be configured. |
| `QuantumGate::Buffer` | Represents a buffer of data. |
| [`QuantumGate::Extender`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender) | Represents a QuantumGate extender. |
| [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) | Represents an IP address. |
| [`QuantumGate::IPEndPoint`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPEndPoint) | Represents an IP endpoint. |
| [`QuantumGate::Local`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local) | Represents a local instance of QuantumGate. |
| [`QuantumGate::LocalEnvironment`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::LocalEnvironment) | Represents the local running environment of a QuantumGate instance. |
| `QuantumGate::PeerEvent` |  |
| `QuantumGate::ProtectedBuffer` | Represents a buffer of sensitive data and uses a special memory allocator which locks memory and prevents it from being swapped to disk, while also erasing memory after being used. |
| [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) | Represents a return value from a function or operation.  |
| `QuantumGate::String` | A typedef for `std::wstring`. Represents a string. |
| [`QuantumGate::UUID`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::UUID) | Represents a Universally Unique Identifier on the QuantumGate network. |

## Structs

| Name | Description |
| --- | --- |
| [`QuantumGate::BinaryIPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BinaryIPAddress) | Contains details about an IP address. |
| [`QuantumGate::EthernetInterface`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::EthernetInterface) | Contains details about an Ethernet interface. |
| [`QuantumGate::IPFilter`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPFilter) | Contains details about an IP filter used to configure access. |
| [`QuantumGate::IPSubnetLimit`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPSubnetLimit) | Contains details about an IP subnet limit used to configure access. |
| [`QuantumGate::PeerAccessSettings`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerAccessSettings) | Contains access settings for a peer. |
| [`QuantumGate::PeerDetails`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerDetails) | Contains details about a peer. |
| [`QuantumGate::PeerKeys`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerKeys) | Contains a public and private key-pair for a peer. |
| [`QuantumGate::PeerQueryParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerQueryParameters) | Used to query a QuantumGate instance for peers. |
| [`QuantumGate::SecurityParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::SecurityParameters) | Used to change or retrieve the security settings of a QuantumGate instance. |
| [`QuantumGate::StartupParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::StartupParameters) | Contains parameters used to start a local instance of QuantumGate. |

## Enums

### `QuantumGate::AccessCheck`
| Value | Description |
| --- | --- |
| `QuantumGate::AccessCheck::IPFilters` | Checks access based on the configured IP filters. |
| `QuantumGate::AccessCheck::IPReputations` | Checks access based on the IP reputation. |
| `QuantumGate::AccessCheck::IPSubnetLimits` | Checks access based on the configured subnet limits. |
| `QuantumGate::AccessCheck::All` | Checks access based on all the above. |


***

### `QuantumGate::ConsoleMessageType`
| Value | Description |
| --- | --- |
| `QuantumGate::ConsoleMessageType::Error` | Indicates an error message. |
| `QuantumGate::ConsoleMessageType::Warning` | Indicates a warning. |
| `QuantumGate::ConsoleMessageType::System` | Indicates a system message. |
| `QuantumGate::ConsoleMessageType::Info` | Indicates normal information. |
| `QuantumGate::ConsoleMessageType::Debug` | Indicates debug information. |

***

### `QuantumGate::ConsoleVerbosity`
| Value | Description |
| --- | --- |
| `Silent` | No console messages are displayed. |
| `Minimal` | Only errors and warnings are displayed. |
| `Normal` | Errors, warnings and system messages are displayed. |
| `Verbose` | Errors, warnings, system and info messages are displayed. |
| `Debug` | Errors, warnings, system, info and debug messages are displayed. |

***

### `QuantumGate::IPAddressFamily`
| Value | Description |
| --- | --- |
| `Unknown` | Indicates an unknown address type. |
| `IPv4` | Indicates an IP version 4 address. |
| `IPv6` | Indicates an IP version 6 address. |

***

### `QuantumGate::IPFilterType`
| Value | Description |
| --- | --- |
| `` |  |
| `` |  |
| `` |  |
| `` |  |

***

### `QuantumGate::PeerAccessDefault`
| Value | Description |
| --- | --- |
| `` |  |
| `` |  |
| `` |  |
| `` |  |

### `QuantumGate::PeerConnectionType`
| Value | Description |
| --- | --- |
| `` |  |
| `` |  |
| `` |  |
| `` |  |

### `QuantumGate::PeerEventType`
| Value | Description |
| --- | --- |
| `` |  |
| `` |  |
| `` |  |
| `` |  |

### `QuantumGate::UUIDSignAlgorithm`
| Value | Description |
| --- | --- |
| `` |  |
| `` |  |
| `` |  |
| `` |  |

### `QuantumGate::UUIDType`
| Value | Description |
| --- | --- |
| `` |  |
| `` |  |
| `` |  |
| `` |  |

### `QuantumGate::SecurityLevel`
| Value | Description |
| --- | --- |
| `` |  |
| `` |  |
| `` |  |
| `` |  |

## Other

| Name | Description |
| --- | --- |
| `QuantumGate::RelayPort` |  |
| `QuantumGate::RelayHop` |  |
| `QuantumGate::IPFilterID` |  |

