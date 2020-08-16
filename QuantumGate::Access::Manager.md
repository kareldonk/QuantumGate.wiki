`QuantumGate::Access::Manager` is a class that represents the Access Manager. Through the Access Manager it's possible to configure a number of different access and security settings, allowing you to control which peers on the QuantumGate network are allowed to connect to and communicate with your local instance. **By default the local instance is locked down as much as possible and you need to explicitly allow connections from IP address ranges and peers.**

A reference to the Access Manager of a QuantumGate instance can be retrieved through the [`
QuantumGate::Local::GetAccessManager`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetAccessManager) function.

### Member functions

#### General

| Name | Description |
| --- | --- |
| [`GetIPAllowed`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::GetIPAllowed) | Checks whether or not an IP address is allowed to connect to the instance. |

#### IP Filters

By default all IP addresses are blocked on the local instance unless a range (or ranges) are allowed through. 

| Name | Description |
| --- | --- |
| [`AddIPFilter`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::AddIPFilter) | Adds an IP filter to the instance. |
| [`RemoveIPFilter`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::RemoveFilter) | Removes an IP filter from the instance. |
| [`RemoveAllIPFilters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::RemoveAllIPFilters) | Removes all IP filters from the instance. |
| [`GetAllIPFilters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::GetAllIPFilters) | Returns a collection of all IP filters on the instance. |

#### IP Subnet Limits

By default there are no IP subnet limits.

| Name | Description |
| --- | --- |
| [`AddIPSubnetLimit`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::AddIPSubnetLimit) | Adds an IP subnet limit to the instance. |
| [`RemoveIPSubnetLimit`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::RemoveIPSubnetLimit) | Removes an IP subnet limit from the instance. |
| [`GetAllIPSubnetLimits`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::GetAllIPSubnetLimits) | Returns a collection of all IP subnet limits on the instance. |

#### IP Reputations

QuantumGate automatically adds IP addresses and maintains their reputation as soon as a peer connects to the local instance. Use these functions to add, set and retrieve reputations for IP addresses.

| Name | Description |
| --- | --- |
| [`SetIPReputation`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::SetIPReputation) | Sets the reputation details for an IP address. |
| [`ResetIPReputation`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::ResetIPReputation) | Resets the reputation for an IP address to the maximum positive score. |
| [`ResetAllIPReputations`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::ResetAllIPReputations) | Resets the reputations of all IP addresses to the maximum positive score. |
| [`GetAllIPReputations`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::GetAllIPReputations) | Returns a collection of all IP reputations. |

#### Peers

By default no peers are allowed unless they have explicitly been added, and/or, unless the Peer Access Default is configured to allow peers to connect by default.

| Name | Description |
| --- | --- |
| [`AddPeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::AddPeer) | Adds access settings for a peer to the instance. |
| [`UpdatePeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::UpdatePeer) | Updates the access settings for a peer on the instance. |
| [`RemovePeer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::RemovePeer) | Removes access settings for a peer from the instance. |
| [`RemoveAllPeers`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::RemoveAllPeers) | Removes all peer access settings from the instance. |
| [`GetPeerAllowed`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::GetPeerAllowed) | Returns whether or not a peer is allowed to connect to the instance. |
| [`SetPeerAccessDefault`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::SetPeerAccessDefault) | Sets the default peer access settings for the instance. |
| [`GetPeerAccessDefault`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::GetPeerAccessDefault) | Returns the default peer access settings for the instance. |
| [`GetAllPeers`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Access::Manager::GetAllPeers) | Returns a collection of all peer access settings for the instance. |