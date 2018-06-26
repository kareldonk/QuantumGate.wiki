The goal with QuantumGate is to create a [peer-to-peer (P2P) network](https://en.wikipedia.org/wiki/Peer-to-peer) based on a P2P protocol that eliminates many of the most important disadvantages and issues that the other P2P protocols have. More precisely, interconnected QuantumGate nodes will resemble a [mesh network](https://en.wikipedia.org/wiki/Mesh_networking).

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/quantumgate_nodes.jpg)

The long-term goal for QuantumGate is to become a platform for distributed computing based on a mesh networking model. In the short term, the goal is to provide developers with networking technology that they can integrate and use in their own applications.

The idea behind QuantumGate began taking shape in the year 2005 and early development in C/C++ began in late 2005. By early 2006 a document was written outlining the long term goals for this platform. This document is available in this repository and you can download it by [clicking here] (PDF).(https://github.com/kareldonk/QuantumGate/blob/master/Docs/Old/QuantumGate.pdf)

Development stopped in 2007, and it wasn't until early 2017 when it started again from the ground up. The document mentioned above, although a bit dated, gives a very good idea of what the final platform is going to become. You'll note that the document mentions the fact that developers will be able to create "extenders" that can run on top of QuantumGate, which will provide various services on the network. 

In 2017 the decision was made to also allow developers in the short term to integrate QuantumGate directly into their own applications (instead of it running separately) and make it available as a library and API. By doing that developers can customize QuantumGate to suit their specific needs, and can build applications that can run on their own private network if desired. **Instead of writing your own networking library and dealing with low level communications and cryptography, QuantumGate can take care of that for you.**

## Architecture

QuantumGate nodes behave as equal peers and can simultaneously function as both clients and servers to other nodes on the network. The local node is also referred to as the "local instance" while other nodes are referred to as "peers".

A QuantumGate node consists of the following main components:

- **QuantumGate Kernel.** Also referred to as the local instance. This performs low level operations like connecting to the network and handling communications based on the QuantumGate protocol. Other tasks include finding peers on the network, maintaining a list of peers and routing messages on the network. This is essentially the gateway to the network. When you use the QuantumGate library and API to build your own application, you can enable or disable some of the functionality to suit your needs.

- **QuantumGate Extenders.** These are software components (plugins) that run on top of the local instance and can provide various services and functionality on the network. Examples of this are file sharing, instant messaging and even crypto-currencies. 

- **Database.** The database can be integrated or run separate from the local instance and is used to store any data the local instance needs to maintain, such as peer information, and also any data that the extenders need to maintain.

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/architecture.jpg)

## Communication

### Compression

By default QuantumGate compresses communications between nodes on the network. Developers of extenders can choose to disable compression when it makes more sense for their particular service (for example when the data that such an extender sends over the network is already compressed). 

### Encryption

QuantumGate encrypts all communications between nodes by default and this cannot be disabled. A number of encryption algorithms are supported, including [post-quantum](https://en.wikipedia.org/wiki/Post-quantum_cryptography) algorithms. The initial [handshake](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Handshake) requires dual key-exchange phases using two [ephemeral](https://en.wikipedia.org/wiki/Ephemeral_key) asymmetric key-pairs to arrive at symmetric session keys that are unique for every connection.

### Routing

QuantumGate supports [relayed connections](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Relays) and can route messages through a variable number of other (randomly chosen) nodes before reaching its destination. This helps to ensure that it will be very difficult to determine the original source and destination of information. Nodes pass along messages on the network without knowing exactly where it came from, and without knowing exactly where its final destination is. This leads to more privacy, and if desired, anonymity.

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/relay_abcdef.jpg)

### Routing Gateways

QuantumGate not only functions as a gateway for the extenders that it hosts, but through the support of [relays](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Relays) can also functions as a gateway for other nodes on the network through which they can route messages and communicate with other nodes on the network. It's possible to set up dedicated gateways as well. These are instances of QuantumGate without any extenders, which do nothing but route messages from one node to another.
