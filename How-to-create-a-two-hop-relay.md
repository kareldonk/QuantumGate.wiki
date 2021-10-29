# Introduction

This tutorial will explain how to create a relayed connection with two hops between two peers using QuantumGate. It's important to read the [basics about relays](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Relays) first before you continue. This tutorial also builds upon the tutorial on [how to create a single hop relay](https://github.com/kareldonk/QuantumGate/wiki/How-to-create-a-single-hop-relay); make sure to try that one out first before you continue.

In this tutorial we'll be making a relayed connection between two peers using two hops. The same techniques can be used to create relays with more than two hops. The following image shows the kind of connection we're going to create.

![](https://github.com/kareldonk/QuantumGate/blob/master/Graphics/Docs/relay_abc.jpg)

The following table shows the information for the peers.

| Peer / Machine | IP Address | TCP Port |
| --- | --- | --- |
| A | 180.98.92.52 | 999 |
| B | 3.134.84.222 | 999 |
| C | 13.58.12.74 | 999 |

On all peers/machines we're going to be running a single instance of QuantumGate that will be configured to listen on TCP port `999` for incoming connections. 

# Configuration requirements

The instances of QuantumGate running on all the peers need to be configured to allow relayed connections and to accept connections from each other's IP addresses. For details on how to do this, refer to the [configuration requirements](https://github.com/kareldonk/QuantumGate/wiki/How-to-create-a-single-hop-relay#configuration-requirements) section of the single hop relay tutorial.

Specifically, peer A will need to be configured to allow connections from peer B's IP address. Peer B will need to be configured to allow connections from **both** peer A and peer C's IP addresses. And peer C will need to be configured to allow connections from peer B's IP address.

For peer B the code to allow peer A and C to connect using their IP addresses is as follows:

```cpp
// Allow only peer A and C's IP addresses on peer B
if (!qg.GetAccessManager().AddIPFilter(L"180.98.92.52/32",
                                       QuantumGate::Access::IPFilterType::Allowed) ||
    !qg.GetAccessManager().AddIPFilter(L"13.58.12.74/32",
                                       QuantumGate::Access::IPFilterType::Allowed))
{
    std::wcout << L"Failed to add IP filters\r\n";
    return -1;
}
```

# Making the connection

The first thing we'll need to do is establish a normal connection from peer A to peer B (the green one in the above image). This is done using the following code on peer A, where we connect to peer B's IP address and TCP port:

```cpp
QuantumGate::ConnectParameters cparams;
cparams.PeerIPEndpoint = QuantumGate::IPEndpoint(QuantumGate::IPEndpoint::Protocol::TCP,
                                                 QuantumGate::IPAddress(L"3.134.84.222"), 999);

const auto cresult = qg.ConnectTo(std::move(cparams));
if (!cresult)
{
    std::wcout << L"Failed to connect (" << cresult << L")\r\n";
    return -1;
}
```

The above overload of the [`QuantumGate::Local::ConnectTo`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local::ConnectTo) function will block until the connection has succeeded or failed. There are other overloads that can be used to asynchronously try to establish a connection.

Assuming the normal connection from peer A to B has succeeded, we can get the Locally Unique Identifier (LUID) of that connection, through which we'll try to make a relayed connection to peer C. We do that as follows, continuing right below the above code:

```cpp
const QuantumGate::Peer& peer = cresult.GetValue();

// Now we try to connect to peer C
QuantumGate::ConnectParameters rcparams;
rcparams.PeerIPEndpoint = QuantumGate::IPEndpoint(QuantumGate::IPEndpoint::Protocol::TCP,
                                                  QuantumGate::IPAddress(L"13.58.12.74"), 999);
// Two hops
rcparams.Relay.Hops = 2;
// Connect through previous connection to peer B
rcparams.Relay.GatewayPeer = peer.GetLUID();

const auto rcresult = qg.ConnectTo(std::move(rcparams));
if (!rcresult)
{
    std::wcout << L"Failed to connect (" << rcresult << L")\r\n";
    return -1;
}

const QuantumGate::Peer& rpeer= rcresult.GetValue();

assert(rpeer.GetRelayed().GetValue() == true);

std::wcout << L"Successfully made two hop relayed connection (peer LUID " << rpeer.GetLUID() << L")\r\n";

```

The above code will cause peer A to ask peer B (the gateway) to establish a two hop relayed connection to peer C. Once peer B receives this request, if it does not already have a normal connection to peer C, it will first establish one to peer C, and then ask peer C to create a relayed connection. Peer A will then connect to peer C through peer B. QuantumGate then returns the [`QuantumGate::Peer`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Peer) of the relayed connection (the yellow one in the above image). The peer LUID of that connection can be used by peer A to communicate with peer C through peer B.

Using the QuantumGateStartup example like in the [single hop relay tutorial](https://github.com/kareldonk/QuantumGate/wiki/How-to-create-a-single-hop-relay), the final code then becomes:

```cpp
const auto result = qg.Startup(params);
if (result.Succeeded())
{
    std::wcout << L"Startup successful\r\nPress Enter to shut down\r\n";

    QuantumGate::ConnectParameters cparams;
    cparams.PeerIPEndpoint = QuantumGate::IPEndpoint(QuantumGate::IPEndpoint::Protocol::TCP,
                                                     QuantumGate::IPAddress(L"3.134.84.222"), 999);

    const auto cresult = qg.ConnectTo(std::move(cparams));
    if (!cresult)
    {
        std::wcout << L"Failed to connect (" << cresult << L")\r\n";
        return -1;
    }

    const QuantumGate::Peer& peer = cresult.GetValue();

    // Now we try to connect to peer C
    QuantumGate::ConnectParameters rcparams;
    rcparams.PeerIPEndpoint = QuantumGate::IPEndpoint(QuantumGate::IPEndpoint::Protocol::TCP,
                                                      QuantumGate::IPAddress(L"13.58.12.74"), 999);
    // Two hops
    rcparams.Relay.Hops = 2;
    // Connect through previous connection to peer B
    rcparams.Relay.GatewayPeer = peer.GetLUID();

    const auto rcresult = qg.ConnectTo(std::move(rcparams));
    if (!rcresult)
    {
        std::wcout << L"Failed to connect (" << rcresult << L")\r\n";
        return -1;
    }

    const QuantumGate::Peer& rpeer = rcresult.GetValue();

    assert(rpeer.GetRelayed().GetValue() == true);

    std::wcout << L"Successfully made two hop relayed connection (peer LUID " << rpeer.GetLUID() << L")\r\n";

    std::wcin.ignore();

    if (!qg.Shutdown())
    {
        std::wcout << L"Shutdown failed\r\n";
    }
}
else
{
    std::wcout << L"Startup failed (" << result << L")\r\n";
    return -1;
}
```
