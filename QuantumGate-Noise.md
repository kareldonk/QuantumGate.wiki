Peers on the QuantumGate network may exchange messages containing useless random data. These special messages are called "noise", and they serve the purpose of:

- padding the message transport to hide the length of useful data being sent
- cover (or dummy) traffic to hide when exactly useful data is being sent and with what frequency.

**The combined purpose of noise is altering the signature of the traffic in order to make [traffic analysis](https://en.wikipedia.org/wiki/Traffic_analysis) more difficult.** Combined with [relays](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Relays) traffic analysis becomes an even greater challenge.

Depending on the configuration, QuantumGate can send noise randomly during a given interval, or, completely saturate all the available bandwidth with noise. In all cases _priority is given to actual data when it's available to transmit_.

Also depending on the configuration, even the signature of the initial handshake can be significantly altered, making it difficult to determine when the handshake begins and ends. For example, with a [`MaxHandshakeDelay`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::SecurityParameters) of 120 seconds, upon establishing the TCP/IP connection, QuantumGate will wait a random number of seconds (up to 120) before actually sending handshake data. In the mean time, many noise messages may be exchanged giving eavesdroppers the impression that the handshake may have been initiated, completed and actual communication has already begun. In addition the frequency and amount of data being exchanged during each handshake will also differ, altering the signature of the handshake and traffic.

QuantumGate provides 5 [`SecurityLevels`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) from `One` to `Five`, each with their own specific noise configurations that increase in aggressiveness, where `Five` is the most aggressive. At the lowest level `One` noise is disabled.

When building your own applications using the QuantumGate library and API, you can choose to enable or disable noise via the [`SetSecurityLevel`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::SetSecurityLevel) member function of the [local](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local) instance. It's also possible to set a `Custom` security level and provide your own [Security Parameters](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::SecurityParameters), tweaking the amount of noise being sent. You may also change these settings at any time while the local instance is running depending on your needs.

Noise **adds additional processing and bandwidth overhead** so it's important to keep this in mind, and you have to make the appropriate trade-offs depending on your situation and needs.