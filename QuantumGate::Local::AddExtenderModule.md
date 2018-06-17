Adds an extender module to the instance with all its extenders. If the instance is running, all the extenders that were added from the module get started. If any extender from the module fails to get added, all extenders from the module get shut down and removed and the module isn't added.

### Signature

```cpp
Result<> AddExtenderModule(const Path& module_path) noexcept;
```
### Parameters

| Name | Description |
| --- | --- |
| `module_path` | A [`QuantumGate::Path`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) object containing the path to the module file. See [QuantumGate Extender Modules](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Extender-Modules) for more details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::ExtenderModuleAlreadyPresent` | The operation failed because the extender module is already present (it may have previously been added). |
| `QuantumGate::ResultCode::ExtenderModuleLoadFailure` | The operation failed because the extender module failed to load. |

