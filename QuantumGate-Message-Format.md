If you intend to use the QuantumGate library and API to build your own applications and/or extenders you don't need to know the information discussed here to get started as QuantumGate takes care of communications for you. This information is provided for those who want to know more about the inner workings.

QuantumGate uses a TCP/IP connection for communications between peers on the network. Once a TCP/IP connection has been established between two peers, they start exchanging messages using a specific format.

# Message Transport

All messages that are exchanged between peers are bundled together into a Message Transport, which can contain up to around 2MB of data. QuantumGate tries to fill the Message Transport as much as possible with data from the send buffer for efficiency before sending it to a peer.

The structure of the Message Transport is as follows:

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message_transport.jpg)

## Optional Random Data Prefix

The Message Transport can optionally be preceded by random data. The purpose of this data is:

- to make it difficult for eavesdroppers to know precisely where the outer header of the Message Transport begins, making it more difficult to read its contents
- to make traffic analysis more difficult because of the random data increasing the difficulty to recognize the protocol being used.

The length of the random data is randomly chosen for every Message Transport being sent. The length of this data for the next Message Transport is communicated to the peer so that it knows what to expect.

## Outer Header



![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message_transport_outerheader.jpg)

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message_transport_innerheader.jpg)

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message.jpg)

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/message_header.jpg)