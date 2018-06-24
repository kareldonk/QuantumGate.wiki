If you intend to use the QuantumGate library and API to build your own applications and/or extenders you don't need to know the information discussed here to get started as QuantumGate takes care of communications for you. This information is provided for those who want to know more about the inner workings.

QuantumGate uses a TCP/IP connection for communications between peers on the network. Once a TCP/IP connection has been established between two peers, they start exchanging messages using a specific format.

# Message Transport

All messages that are exchanged between peers are bundled together into a Message Transport, which can contain up to around 2MB of data. QuantumGate tries to fill the Message Transport as much as possible with data from the send buffer for efficiency before sending it to a peer.

The structure of the Message Transport is as follows:

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message_transport.jpg)

## Optional Random Data Prefix

The Message Transport can optionally be preceded by random data. The purpose of this data is:

- to make it difficult for eavesdroppers to know precisely where the outer header of the Message Transport begins, making it more difficult to read its contents and
- to make traffic analysis more difficult because of the random data increasing the difficulty to recognize the protocol being used.

The length of the random data is randomly chosen for every Message Transport being sent. Peers communicate the length of this data to each other through the inner header of the Message Transport for every following Message Transport that they send so that they know what to expect.

## Outer Header

The outer header of the Message Transport contains its length as well as a seed to be used as a nonce for this message, as well as an hash based Message Authentication Code (HMAC) of the inner header and message data. It's structure is as follows:

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message_transport_outerheader.jpg)

### Data Size

The size of the Message Transport uses only 20 bits of the first 4 bytes, while the remaining bits are random. In addition, the exact position of the 20 useful bits can differ based on the configuration of the local instance. For example, when a `GlobalSharedSecret` is specified in the [`StartupParameters`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::StartupParameters), the position of the 20 useful bits will depend on the `GlobalSharedSecret` that is specified. This makes it difficult for eavesdroppers who managed to find out where the outer header begins, to determine the size of the Message Transport, unless they know the global shared secret. And without knowing the size of the Message Transport, it becomes difficult to read the data it contains, and to know where the next Message Transport begins.

### Nonce Seed

The nonce seed is a unique number used for every Message Transport that is sent, and serves to derive a nonce or initialization vector (IV) for encryption and decryption of the inner header and message data. During the initial phase of the handshake, **before the primary symmetric session keys have been derived by both peers**, this number is also used to derive a "secret" that can be used to generate keys to encrypt/decrypt the inner header and message data. The purpose of this is to obfuscate the data and make it appear to be random in order to make traffic analysis more difficult. As soon as the primary symmetric session keys have been derived during the handshake, they are used to encrypt the inner header and message data.

### Message Authentication Code (HMAC)

The HMAC serves to verify and authenticate the encrypted inner header and message data to make sure they have not been tampered with while being in transit. **Before** QuantumGate attempts to decrypt the inner header and message data, it first uses the HMAC to verify and authenticate the data using all available symmetric session keys.

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message_transport_innerheader.jpg)

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message.jpg)

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message_header.jpg)