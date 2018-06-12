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

### [`QuantumGate::AsymmetricAlgorithm`](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms)

***

### [`QuantumGate::CompressionAlgorithm `](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms)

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
| `QuantumGate::ConsoleVerbosity::Silent` | No console messages are displayed. |
| `QuantumGate::ConsoleVerbosity::Minimal` | Only errors and warnings are displayed. |
| `QuantumGate::ConsoleVerbosity::Normal` | Errors, warnings and system messages are displayed. |
| `QuantumGate::ConsoleVerbosity::Verbose` | Errors, warnings, system and info messages are displayed. |
| `QuantumGate::ConsoleVerbosity::Debug` | Errors, warnings, system, info and debug messages are displayed. |

***

### [`QuantumGate::HashingAlgorithm`](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms)

***

### `QuantumGate::IPAddressFamily`
| Value | Description |
| --- | --- |
| `QuantumGate::IPAddressFamily::Unknown` | Indicates an unknown address type. |
| `QuantumGate::IPAddressFamily::IPv4` | Indicates an IP version 4 address. |
| `QuantumGate::IPAddressFamily::IPv6` | Indicates an IP version 6 address. |

***

### `QuantumGate::IPFilterType`
| Value | Description |
| --- | --- |
| `QuantumGate::IPFilterType::Allowed` | Indicates that the filter allows access. |
| `QuantumGate::IPFilterType::Blocked` | Indicates that the filter blocks access. |

***

### `QuantumGate::PeerAccessDefault`
| Value | Description |
| --- | --- |
| `QuantumGate::PeerAccessDefault::Allowed` | Indicates that peers should be allowed access by default. |
| `QuantumGate::PeerAccessDefault::NotAllowed` | Indicates that peers should be denied access by default. |

***

### `QuantumGate::PeerConnectionType`
| Value | Description |
| --- | --- |
| `QuantumGate::PeerConnectionType::Unknown` | Indicates an unknown connection type. |
| `QuantumGate::PeerConnectionType::Inbound` | Indicates an inbound connection. |
| `QuantumGate::PeerConnectionType::Outbound` | Indicates an outbound connection. |

***

### `QuantumGate::PeerEventType`
| Value | Description |
| --- | --- |
| `QuantumGate::PeerEventType::Unknown` | Indicates an unknown event. |
| `QuantumGate::PeerEventType::Connected` | Indicates a connect event. |
| `QuantumGate::PeerEventType::Disconnected` | Indicates a disconnect event. |
| `QuantumGate::PeerEventType::Message` | Indicates a message event. |

***

### `QuantumGate::ResultCode`
| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::FailedRetry` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::NotRunning` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::InvalidArgument` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::NotAllowed` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::FailedListenerManagerStartup` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::FailedPeerManagerStartup` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::FailedRelayManagerStartup` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::FailedExtenderManagerStartup` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::FailedKeyGenerationManagerStartup` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::NoPeersForRelay` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::PeerNotFound` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::PeerNotReady` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::PeerNoExtender` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::PeerAlreadyExists` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::AddressInvalid` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::AddressMaskInvalid` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::ExtenderNotFound` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::ExtenderAlreadyPresent` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::ExtenderObjectDifferent` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::ExtenderAlreadyRemoved` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::ExtenderTooMany` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::ExtenderHasNoLocalInstance` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::ExtenderModuleAlreadyPresent` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::ExtenderModuleLoadFailure` | Refer to other documentation for details. |
| `QuantumGate::ResultCode::ExtenderModuleNotFound` | Refer to other documentation for details. |

***

### [`QuantumGate::SymmetricAlgorithm`](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms)

***

### `QuantumGate::UUIDSignAlgorithm`
| Value | Description |
| --- | --- |
| `QuantumGate::UUIDSignAlgorithm::None` | No algorithm. |
| `QuantumGate::UUIDSignAlgorithm::ECDSA_PRIME256V1` | The Prime256v1 algorithm. |
| `QuantumGate::UUIDSignAlgorithm::EDDSA_ED25519` | The ED25519 algorithm. |

***

### `QuantumGate::UUIDType`
| Value | Description |
| --- | --- |
| `QuantumGate::UUIDType::Unknown` | Indicates an unknown type. |
| `QuantumGate::UUIDType::Peer` | Indicates a peer UUID. |
| `QuantumGate::UUIDType::Extender` | Indicates an extender UUID. |

***

### `QuantumGate::SecurityLevel`
| Value | Description |
| --- | --- |
| `QuantumGate::SecurityLevel::One` | The first security level. |
| `QuantumGate::SecurityLevel::Two` | The second security level. |
| `QuantumGate::SecurityLevel::Three` | The third security level. |
| `QuantumGate::SecurityLevel::Four` | The fourth security level. |
| `QuantumGate::SecurityLevel::Five` | The fifth security level. |
| `QuantumGate::SecurityLevel::Custom` | A custom security level. |

## Other

| Name | Description |
| --- | --- |
| `QuantumGate::RelayPort` |  |
| `QuantumGate::RelayHop` |  |
| `QuantumGate::IPFilterID` |  |

