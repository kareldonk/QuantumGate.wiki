Callback functions are used within QuantumGate to asynchronously notify you of certain events taking place on an instance. They are usually passed in as a parameter to another function call. The basic type of a callback function is [`QuantumGate::Callback`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Callback). The signature of the function is specified as a template parameter. 

Certain often used callback function types are declared with `using` statements to make them easier to handle as parameters and to make the code more readable.

## `ConnectCallback`

This callback function gets called after the instance has tried to establish a connection and was either successful or failed.

### Signature

```cpp
Callback<void(const PeerLUID pluid, const PeerUUID puuid,
    const bool success, const Int error_code)>;
```

### Parameters

| Name | Description |
| --- | --- |
| `pluid` | The Locally Unique Identifier of the peer. |
| `puuid` | The Universally Unique Identifier of the peer. |
| `success` | Indicates whether the connection was successfully made (`true` if so). |
| `error_code` | The error code if there was an error (`0` if successful). |

## `DisconnectCallback`

This callback function gets called when a peer has been disconnected.

### Signature

```cpp
Callback<void(const PeerLUID pluid, const PeerUUID puuid)>;
```

### Parameters

| Name | Description |
| --- | --- |
| `pluid` | The Locally Unique Identifier of the peer. |
| `puuid` | The Universally Unique Identifier of the peer. |


## `ExtenderStartupCallback`

This callback function gets called by the QuantumGate instance to notify an extender to initialize and startup.

### Signature

```cpp
Callback<const bool(void)>;
```

### Return values

The extender should return a `bool` value indicating whether or not it was successfully initialized (`true`) or not (`false`). If the extender failed to initialize, the QuantumGate instance will ignore it.

## `ExtenderPostStartupCallback`

This callback function gets called by the QuantumGate instance to notify an extender of the fact that the startup procedure for this extender has been completed successfully and the extender can now interact with the instance.

### Signature

```cpp
Callback<void(void)>;
```

## `ExtenderPreShutdownCallback`

This callback function gets called by the QuantumGate instance to notify an extender that the shut down procedure has been initiated for this extender. The extender should stop all activity and prepare for deinitialization before returning from this function.

### Signature

```cpp
Callback<void(void)>;
```

## `ExtenderShutdownCallback`

This callback function gets called by the QuantumGate instance to notify an extender that it has been shut down completely and should now deinitialize and free resources.

### Signature

```cpp
Callback<void(void)>;
```

## `ExtenderPeerEventCallback`

This callback function gets called by the QuantumGate instance to notify an extender of a peer event.

### Signature

```cpp
Callback<void(PeerEvent&& event)>;
```

### Parameters

| Name | Description |
| --- | --- |
| `event` | A [`QuantumGate::PeerEvent`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerEvent) object containing details about the event. |

## `ExtenderPeerMessageCallback`

This callback function gets called by the QuantumGate instance to notify an extender of a peer message event.

### Signature

```cpp
Callback<const std::pair<bool, bool>(PeerEvent&& event)>;
```

### Parameters

| Name | Description |
| --- | --- |
| `event` | A [`QuantumGate::PeerEvent`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::PeerEvent) object containing details about the event. |

### Return values

The extender should return a `std::pair` containing two `bool` values. The first value should indicate **whether or not the message was recognized and handled** (`true` if so, otherwise `false`), while the second value should indicate **whether the message was successfully handled** or not (`true` if so, otherwise `false`).

Based on the return value, the QuantumGate instance can determine whether or not a peer is misbehaving and can take appropriate measures.
