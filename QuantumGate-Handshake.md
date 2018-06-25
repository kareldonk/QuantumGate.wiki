QuantumGate uses a TCP/IP connection for communications between peers on the network. Once a TCP/IP connection has been established between two peers, they start communicating using a specific format. The first part of communications between two peers involves the handshake, which can schematically be seen below.

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/handshake.jpg)

The handshake can be divided into 6 phases which are discussed in more detail below.

## Meta Exchange

During the Meta Exchange phase of the handshake peers exchange protocol version and [supported algorithms](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms) with each other. Once this information has been exchanged, the algorithms that will be used for the session are chosen.

Unless a [Global Shared Secret](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::StartupParameters) has been specified for both peers (which can be done if you're building your own applications using the QuantumGate library and API), communications during this phase are **not yet _securely_ encrypted**. QuantumGate does however encrypt communications using symmetric keys derived from the [Nonce Seed in the Message Transport](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Message-Transport), _and although this is not secure, it simply serves to make the traffic look random to make traffic analysis more difficult._

## Primary Key Exchange

Depending on the chosen primary [`AsymmetricAlgorithm`](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms) [ephemeral](https://en.wikipedia.org/wiki/Ephemeral_key) public key(s) is/are exchanged in order to arrive at a shared secret. 

Note that up to this point, _unless a Global Shared Secret was used_, an eavesdropper would be able to read communications between the peers, including the exchanged public keys. 

Once the peers have used the exchanged public keys to arrive at a primary shared secret, primary symmetric session keys are derived, and **the peers begin securely encrypting communications from this point on using those keys.**

## Secondary Key Exchange

Depending on the chosen secondary [`AsymmetricAlgorithm`](https://github.com/kareldonk/QuantumGate/wiki/Supported-Algorithms) [ephemeral](https://en.wikipedia.org/wiki/Ephemeral_key) public key(s) is/are exchanged in order to arrive at a secondary shared secret. 

Note that unless an eavesdropper was able to break the asymmetric algorithm used during the primary key exchange, they won't know the public keys being exchanged during this phase because of the encryption.

Once the peers have a secondary shared secret, secondary symmetric session keys are derived, and **the peers begin securely encrypting communications from this point on using those keys.**

You'll note that the secondary key exchange is similar to the primary key exchange. The purpose of the secondary key exchange is to allow for a second asymmetric algorithm to be used, specifically one that is [quantum-resistant](https://en.wikipedia.org/wiki/Post-quantum_cryptography). 

To find out the secondary symmetric session keys being used, an attacker would first have to break the primary asymmetric algorithm, and then proceed to break the secondary asymmetric algorithm in order to get to the secondary symmetric session keys.

Once the secondary symmetric session keys are available to be used, the peers stop using the primary symmetric session keys for encrypting new messages. The primary symmetric session keys can still be used for a brief period to decrypt messages that were still in transit and encrypted using those keys.

