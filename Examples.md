## Example Projects

These example projects can be found in the `Examples` folder in the project root.

| Name | Description |
|------|-------------|
| **QuantumGateStartup** | This example demonstrates the basic steps to follow to initialize and start the [QuantumGate Local](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Local) instance. The important code can be found in the `QuantumGateStartup.cpp` file. Refer to the comments in that file for details. |
| **QuantumGateExtender** | This example shows the minimal code required to write a [QuantumGate Extender](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Extender). The important code can be found in the `MinimalExtender.h` and `MinimalExtender.cpp` files. In addition, the `QuantumGateExtender.cpp` file demonstrates how to initialize the QuantumGate local instance, add the extender to it and then start the local instance. Refer to the comments in those files for details. |
| **QuantumGateExtenderModule** | This example shows the minimal code required to write a [QuantumGate Extender Module](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Extender-Modules). The important code can be found in the `QuantumGateExtenderModule.cpp` file. Refer to the comments in that file for details. |
| **QuantumGateConsole** | This example shows how to write a custom Console Output class. This may be necessary to customize [QuantumGate's console](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Console) output or to redirect that output to another destination (for example a file or a UI control). The important code can be found in the `TestConsole.h` file. In addition, the `QuantumGateConsole.cpp` file demonstrates how to use the custom Console Output class and redirect the QuantumGate console output to an instance of the custom class. Refer to the comments in those files for details. |

## Other Examples

| Name | Description |
|------|-------------|
| **TestApp** | The TestApp was developed to test most of the features of QuantumGate. You can find examples of how to use most of the QuantumGate API in this application. The source code can be found in the `Test\TestApp` folder in the project root. |
| **TestExtender** | The TestExtender was developed to test QuantumGate's core functionality. It's very simple and basic but demonstrates, among other things, sending text messages (chat) and files to other connected peers. The source code for the TestExtender can be found in the `Test\TestExtender` folder in the project root. The TestExtender is integrated in the TestApp and its functionality can be accessed through that application. |
| **Socks5Extender** | The Socks5Extender was developed to demonstrate the possibility of a SOCKS5 interface to communicate through QuantumGate nodes (via normal connections or relays) similar to TOR. It currently only supports TCP connections. The source code can be found in the `Test\Socks5Extender` folder in the project root. The Socks5Extender is also integrated in the TestApp, and its functionality can be tried through that application. |
| **Socks5ExtenderModule** | The Socks5ExtenderModule integrates the Socks5Extender into a [QuantumGate Extender Module](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Extender-Modules) which can, for example, be loaded via the TestApp as an alternate way of loading and adding the Socks5Extender to the local instance. The source code can be found in the `Test\Socks5ExtenderModule` folder in the project root. |