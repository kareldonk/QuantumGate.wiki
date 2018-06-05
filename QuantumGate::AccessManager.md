`QuantumGate::AccessManager` is a class that represents the Access Manager. Through the Access Manager it's possible to configure a number of different access and security settings, allowing you to control which peers on the QuantumGate network are allowed to connect to and communicate with your local instance.

A reference to the Access Manager of a QuantumGate instance can be retrieved through the [`
QuantumGate::Local::GetAccessManager`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetAccessManager) function.

### Member functions

#### General

| Name | Description |
| --- | --- |
| [`IsIPAllowed`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::AccessManager::IsIPAllowed) | Checks whether or not an IP address is allowed to connect to the instance. |

#### IP Filters

| Name | Description |
| --- | --- |
| [`AddIPFilter`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::AccessManager::AddIPFilter) | Adds an IP filter to the instance. |
| [`RemoveIPFilter`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::AccessManager::RemoveFilter) | Removes an IP filter from the instance. |
| [`RemoveAllIPFilters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::AccessManager::RemoveAllIPFilters) | Removes all IP filters from the instance. |
| [`GetAllIPFilters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::AccessManager::GetAllIPFilters) | Returns a collection of all IP filters on the instance. |

#### IP Subnet Limits

| Name | Description |
| --- | --- |
| [`AddIPSubnetLimit`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::AccessManager::AddIPSubnetLimit) | Adds an IP subnet limit to the instance. |
| [`RemoveIPSubnetLimit`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::AccessManager::RemoveIPSubnetLimit) | Removes an IP subnet limit from the instance. |
| [`GetAllIPSubnetLimits`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::AccessManager::GetAllIPSubnetLimits) | Returns a collection of all IP subnet limits on the instance. |

#### Peers

| Name | Description |
| --- | --- |
| `AddPeer` | Adds peer access settings to the instance. |
| `UpdatePeer` | Updates the peer access settings for a peer on the instance. |
| `RemovePeer` | Removes peer access settings from the instance. |
| `RemoveAllPeers` | Removes all peer access settings from the instance. |
| `IsPeerAllowed` | Returns whether or not a peer is allowed to connect to the instance. |
| `SetPeerAccessDefault` | Sets the default peer access settings for the instance. |
| `GetPeerAccessDefault` | Returns the default peer access settings for the instance. |
| `GetAllPeers` | Returns a collection of all peer access settings on the instance. |