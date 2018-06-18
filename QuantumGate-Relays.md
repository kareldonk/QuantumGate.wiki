QuantumGate supports relayed connections between instances (nodes or peers) on the network. Relayed connections offer advantages and disadvantages. Some of the advantages of relayed connections are increased privacy and the possibility to evade restrictions (such as censorship and traffic analysis/shaping). A disadvantage is the decrease in efficiency, having to do with more bandwidth and processing overhead.

Relayed connections to other peers can be made over a variable number of hops, starting with just a single hop.

### Single hop relay

While a single hop relay doesn't offer advantages in terms of privacy, it does offer some benefits among which a doubling of the amount of encryption being used and altering the signature of the traffic.

A single hop relay starts off with a normal connection from A to B, through which a second relayed connection is made.

### Multiple hop relay

Relays with multiple hops offer more privacy. A multi-hop relay between A and C might start with A establishing a normal connection to B, and then asking B to connect to C, after which A can connect to C through B. 