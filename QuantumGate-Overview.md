QuantumGate will always be active and running on the background on a device, communicating with the network and performing various tasks the user, or software that makes use of its features, have instructed it to do. It will ofcourse be possible to turn off QuantumGate if needed, and disconnect from the network. However, as a result, software and services on the device that depend on QuantumGate may not work or will only work partially. 
The idea however is to have QuantumGate always running in the background and connected to the network. The reason for this will become more apparent in other sections of this document.

QuantumGate consists of the following main components:

- **QuantumGate Kernel.** Also referred to as the local instance. This performs low level operations like connecting to the network and handling communications based on the QuantumGate protocol. Other tasks include finding peers on the network, maintaining a list of peers and routing messages on the network. This is essentially the gateway to the network. When you use the QuantumGate library and API to build your own application, you can enable or disable some of the functionality to suit your needs.

- **QuantumGate Extenders.** These are software components (plugins) that run on top of the local instance and can provide various services and functionality on the network. Examples of this are file sharing, instant messaging and even crypto-currencies. 

- **Database.** The database can be integrated or run separate from the local instance and is used to store any data the local instance needs to maintain, such as peer information, and also any data that the extenders need to maintain.

