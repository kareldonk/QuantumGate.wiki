Enables relayed connections for the instance. When relayed connections are enabled the instance can connect to other peers via relays, and can itself participate as a relay for other peers.

### Signature

```cpp
const Result EnableRelays() noexcept;
```

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::FailedNotRunning` | The operation failed because the QuantumGate instance wasn't running. |

