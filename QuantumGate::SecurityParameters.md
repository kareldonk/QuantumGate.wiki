`QuantumGate::SecurityParameters` is a `struct` used to change or retrieve the security settings of a QuantumGate instance.

### Definition

```cpp
struct SecurityParameters
{
    struct
    {
        bool UseConditionalAcceptFunction{ true };
        std::chrono::milliseconds MaxHandshakeDelay{ 0 };
        std::chrono::seconds MaxHandshakeDuration{ 0 };
        std::chrono::seconds IPReputationImprovementInterval{ 0 };
        SizeT IPMaxConnectionAttemptsPerInterval{ 0 };
        std::chrono::seconds IPConnectionAttemptsInterval{ 0 };
    } General;

    struct
    {
        std::chrono::seconds ConnectTimeout{ 0 };
        std::chrono::seconds GracePeriod{ 0 };	
        SizeT IPMaxConnectionAttemptsPerInterval{ 0 };
        std::chrono::seconds IPConnectionAttemptsInterval{ 0 };
    } Relay;

    struct
    {
        std::chrono::seconds AgeTolerance{ 0 };
        std::chrono::seconds ExtenderGracePeriod{ 0 };
        SizeT MinRandomDataPrefixSize{ 0 };
        SizeT MaxRandomDataPrefixSize{ 0 };
        SizeT MinInternalRandomDataSize{ 0 };
        SizeT MaxInternalRandomDataSize{ 0 };
    } Message;

    struct
    {
        bool Enabled{ false };
        std::chrono::seconds TimeInterval{ 0 };
        SizeT TimeIntervalMinMessages{ 0 };
        SizeT TimeIntervalMaxMessages{ 0 };
        SizeT TimeIntervalMinMessageSize{ 0 };
        SizeT TimeIntervalMaxMessageSize{ 0 };
    } Noise;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `General::UseConditionalAcceptFunction` | Whether to use the conditional accept function before accepting connections. |
| `General::MaxHandshakeDelay` | The maximum number of milliseconds to delay a handshake. This should be smaller than the handshake duration. |
| `General::MaxHandshakeDuration` | The maximum number of seconds a handshake may last after connecting before the peer is disconnected. This should be larger than the handshake delay. |
| `General::IPReputationImprovementInterval` | The period of time in seconds after which the reputation of an IP address gets slightly improved. |
| `General::IPMaxConnectionAttemptsPerInterval` | The maximum number of allowed connection attempts per interval before the IP address gets blocked. |
| `General::IPConnectionAttemptsInterval` | The period of time in seconds after which the connection attempts are reset to 0 for an IP address. |
| `Relay::ConnectTimeout` | The maximum number of seconds to wait for a relay link to be established. |
| `Relay::GracePeriod` | The number of seconds after a relay is closed to still silently accept messages for that relay link. |
| `Relay::IPMaxConnectionAttemptsPerInterval` | The maximum number of allowed relay connection attempts per interval before the IP address gets blocked |
| `Relay::IPConnectionAttemptsInterval` | The period of time in seconds after which the relay connection attempts are reset to 0 for an IP address |
| `Message::AgeTolerance` | The maximum age of a message in seconds before it's not accepted. |
| `Message::ExtenderGracePeriod` | The number of seconds after an extender is removed to still silently accept messages for that extender. |
| `Message::MinRandomDataPrefixSize` | The minimum size in bytes of the random data prefix sent with messages. |
| `Message::MaxRandomDataPrefixSize` | The maximum size in bytes of the random data prefix sent with messages. |
| `Message::MinInternalRandomDataSize` | The minimum size in bytes of random data sent with each message. |
| `Message::MaxInternalRandomDataSize` | The maximum size in bytes of random data sent with each message. |
| `Noise::Enabled` | Whether sending of noise messages is enabled. |
| `Noise::TimeInterval` | Noise time interval in seconds. |
| `Noise::TimeIntervalMinMessages` | The minimum number of noise messages to send in given time interval. |
| `Noise::TimeIntervalMaxMessages` | The maximum number of noise messages to send in given time interval. |
| `Noise::TimeIntervalMinMessageSize` | The minimum size of a noise message in bytes. |
| `Noise::TimeIntervalMaxMessageSize` | The maximum size of noise message in bytes. |
