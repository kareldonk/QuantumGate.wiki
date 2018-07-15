`QuantumGate::SecurityParameters` is a `struct` used to change or retrieve the security settings of a QuantumGate instance.

### Definition

```cpp
struct SecurityParameters
{
    struct
    {
        bool UseConditionalAcceptFunction{ true };
        std::chrono::seconds ConnectTimeout{ 0 };
        std::chrono::milliseconds MaxHandshakeDelay{ 0 };
        std::chrono::seconds MaxHandshakeDuration{ 0 };
        std::chrono::seconds IPReputationImprovementInterval{ 0 };

        struct
        {
            Size MaxPerInterval{ 0 };
            std::chrono::seconds Interval{ 0 };
        } IPConnectionAttempts;
    } General;

    struct
    {
        std::chrono::seconds MinInterval{ 0 };
        std::chrono::seconds MaxInterval{ 0 };
        std::chrono::seconds MaxDuration{ 0 };
        Size RequireAfterNumProcessedBytes{ 0 };
    } KeyUpdate;

    struct
    {
        std::chrono::seconds ConnectTimeout{ 0 };
        std::chrono::seconds GracePeriod{ 0 };	

        struct
        {
            Size MaxPerInterval{ 0 };
            std::chrono::seconds Interval{ 0 };
        } IPConnectionAttempts;
    } Relay;

    struct
    {
        std::chrono::seconds AgeTolerance{ 0 };
        std::chrono::seconds ExtenderGracePeriod{ 0 };
        Size MinRandomDataPrefixSize{ 0 };
        Size MaxRandomDataPrefixSize{ 0 };
        Size MinInternalRandomDataSize{ 0 };
        Size MaxInternalRandomDataSize{ 0 };
    } Message;

    struct
    {
        bool Enabled{ false };
        std::chrono::seconds TimeInterval{ 0 };
        Size MinMessagesPerInterval{ 0 };
        Size MaxMessagesPerInterval{ 0 };
        Size MinMessageSize{ 0 };
        Size MaxMessageSize{ 0 };
    } Noise;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `General::UseConditionalAcceptFunction` | Whether to use the conditional accept function before accepting connections. |
| `General::ConnectTimeout` | The maximum number of seconds to wait for a connection to be established. |
| `General::MaxHandshakeDelay` | The maximum number of milliseconds to delay a handshake. This should be smaller than the handshake duration. |
| `General::MaxHandshakeDuration` | The maximum number of seconds a handshake may last after connecting before the peer is disconnected. This should be larger than the handshake delay. |
| `General::IPReputationImprovementInterval` | The period of time in seconds after which the reputation of an IP address gets slightly improved. |
| `General::IPConnectionAttempts::MaxPerInterval` | The maximum number of allowed connection attempts per interval before the IP address gets blocked. |
| `General::IPConnectionAttempts::Interval` | The period of time in seconds after which the connection attempts are reset to 0 for an IP address. |
| `KeyUpdate::MinInterval` | Minimum number of seconds to wait before initiating an encryption key update. |
| `KeyUpdate::MaxInterval` | Maximum number of seconds to wait before initiating an encryption key update. |
| `KeyUpdate::MaxDuration` | Maximum number of seconds that an encryption key update may last after initiation. |
| `KeyUpdate::RequireAfterNumProcessedBytes` | Number of bytes that may be encrypted/decrypted using a single symmetric key after which to require a key update. Should be larger than `10485760` (10MB). |
| `Relay::ConnectTimeout` | The maximum number of seconds to wait for a relay link to be established. |
| `Relay::GracePeriod` | The number of seconds after a relay is closed to still silently accept messages for that relay link. |
| `Relay::IPConnectionAttempts::MaxPerInterval` | The maximum number of allowed relay connection attempts per interval before the IP address gets blocked |
| `Relay::IPConnectionAttempts::Interval` | The period of time in seconds after which the relay connection attempts are reset to 0 for an IP address |
| `Message::AgeTolerance` | The maximum age of a message in seconds before it's not accepted. |
| `Message::ExtenderGracePeriod` | The number of seconds after an extender is removed to still silently accept messages for that extender. |
| `Message::MinRandomDataPrefixSize` | The minimum size in bytes of the random data prefix sent with messages. |
| `Message::MaxRandomDataPrefixSize` | The maximum size in bytes of the random data prefix sent with messages. |
| `Message::MinInternalRandomDataSize` | The minimum size in bytes of random data sent with each message. |
| `Message::MaxInternalRandomDataSize` | The maximum size in bytes of random data sent with each message. |
| `Noise::Enabled` | Whether sending of noise messages is enabled. |
| `Noise::TimeInterval` | Noise time interval in seconds. |
| `Noise::MinMessagesPerInterval` | The minimum number of noise messages to send in given time interval. |
| `Noise::MaxMessagesPerInterval` | The maximum number of noise messages to send in given time interval. |
| `Noise::MinMessageSize` | The minimum size of a noise message in bytes. |
| `Noise::MaxMessageSize` | The maximum size of a noise message in bytes. |
