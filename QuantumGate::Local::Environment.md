`QuantumGate::Local::Environment` is a class that allows you to retrieve details about the local environment. An instance of this class can be retrieved via the [`QuantumGate::Local::GetEnvironment`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::GetEnvironment) member function.

### Member functions

| Name | Description |
| --- | --- |
| [`GetHostname`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Environment::GetHostname) | Gets the host name of the system. |
| [`GetUsername`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Environment::GetUsername) | Gets the user name that the QuantumGate local instance is running under. |
| [`GetAddresses`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Environment::GetAddresses) | Gets details about the network addresses for the local instance. |
| [`GetEthernetInterfaces`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Environment::GetEthernetInterfaces) | Gets details about the Ethernet interfaces on the system, including their IP- and MAC addresses. |
| [`GetBluetoothRadios`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Environment::GetBluetoothRadios) | Gets details about the Bluetooth radios on the system, including their Bluetooth addresses. |
| [`GetBluetoothDevices`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::Environment::GetBluetoothDevices) | Gets details about Bluetooth devices that are connected to the system, or are nearby and discoverable. |