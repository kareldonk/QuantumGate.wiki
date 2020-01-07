This tutorial will explain how to create a single hop relay connection between two peers using QuantumGate. It's important to read the [basics about relays](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Relays) first before you continue.

The following image shows the kind of connection we're going to create.

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/relay_ab.jpg)

The following table shows the information for both peers.

| Peer / Machine | IP Address | Port |
| --- | --- | --- |
| A | 3.134.84.22 | 999 |
| B | 13.58.12.74 | 999 |

On both peers/machines we're going to be running a single instance of QuantumGate which will be configured to listen on TCP port `999` for incoming connections. Apart from configuring QuantumGate's security and access settings, it's important that you configure any firewall (for example the Windows Firewall) on both machines to allow accepting incoming TCP connections on port 999.

