The idea behind QuantumGate came to me in 2005 and early development in C++ began in late 2005. By early 2006 a document was written up outlining the goals. This document is available in this repository and you can download it by [clicking here.](https://github.com/kareldonk/QuantumGate/blob/master/Docs/Old/QuantumGate.pdf) I recommend reading it to get a general idea of where this project is headed.

QuantumGate consists of the following main components:

- **QuantumGate Kernel.** Also referred to as the local instance. This performs low level operations like connecting to the network and handling communications based on the QuantumGate protocol. Other tasks include finding peers on the network, maintaining a list of peers and routing messages on the network. This is essentially the gateway to the network. When you use the QuantumGate library and API to build your own application, you can enable or disable some of the functionality to suit your needs.

- **QuantumGate Extenders.** These are software components (plugins) that run on top of the local instance and can provide various services and functionality on the network. Examples of this are file sharing, instant messaging and even crypto-currencies. 

- **Database.** The database can be integrated or run separate from the local instance and is used to store any data the local instance needs to maintain, such as peer information, and also any data that the extenders need to maintain.

