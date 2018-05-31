Use this function to start the QuantumGate local instance.

### Signature

```cpp
const Result Startup(const StartupParameters& params) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `params` | Startup parameters. See `StartupParameters` for details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

- `QuantumGate::ResultCode::Succeeded`
- `QuantumGate::ResultCode::Failed`
- `QuantumGate::ResultCode::FailedInvalidArgument`
- `QuantumGate::ResultCode::FailedListenerManagerStartup`
- `QuantumGate::ResultCode::FailedPeerManagerStartup`
- `QuantumGate::ResultCode::FailedRelayManagerStartup`
- `QuantumGate::ResultCode::FailedExtenderManagerStartup`
- `QuantumGate::ResultCode::FailedKeyGenerationManagerStartup`

### Example

```cpp
#include "QuantumGate.h"

#include <iostream>
#include <thread>
#include <chrono>

using namespace std::literals;

int main()
{
	// Send console output to terminal
	QuantumGate::Console::SetOutput(std::make_shared<QuantumGate::Console::TerminalOutput>());
	QuantumGate::Console::SetVerbosity(QuantumGate::ConsoleVerbosity::Debug);

	QuantumGate::StartupParameters params;

	// Create a UUID for the local peer with matching keypair;
	// normally you should do this once and save and reload the UUID
	// and keys. The UUID and public key can be shared with other peers.
	auto[success, uuid, keys] = QuantumGate::UUID::Create(QuantumGate::UUIDType::Peer, QuantumGate::UUIDSignAlgorithm::ECDH_X25519);
	if (success)
	{
		params.UUID = uuid;
		params.Keys = std::move(*keys);
	}
	else
	{
		std::wcout << "Failed to create peer UUID";
		return -1;
	}

	// Set the supported algorithms
	params.SupportedAlgorithms.HashingAlgorithms = {
		QuantumGate::HashingAlgorithm::BLAKE2B512
	};
	params.SupportedAlgorithms.PrimaryAsymetricAlgorithms = {
		QuantumGate::AsymetricAlgorithm::ECDH_X25519
	};
	params.SupportedAlgorithms.SecondaryAsymetricAlgorithms = {
		QuantumGate::AsymetricAlgorithm::KEM_NTRUPRIME
	};
	params.SupportedAlgorithms.SymetricAlgorithms = {
		QuantumGate::SymetricAlgorithm::CHACHA20_POLY1305
	};
	params.SupportedAlgorithms.CompressionAlgorithms = {
		QuantumGate::CompressionAlgorithm::ZSTANDARD
	};

	// Start listening for incoming connections on startup
	params.EnableListeners = true;

	// Listen for incoming connections on these ports
	params.ListenerPorts = { 9000, 9001 };

	// Start extenders on startup
	params.EnableExtenders = true;

	QuantumGate::Local qg;

	// Add any extenders here

	if (qg.Startup(params) == QuantumGate::ResultCode::Succeeded)
	{
		std::wcout << L"Startup successful\r\nPress Enter to shut down";

		std::wcin.ignore();

		qg.Shutdown();
	}
	else
	{
		std::wcout << L"Startup failed";
		return -1;
	}

	return 0;
}
```
