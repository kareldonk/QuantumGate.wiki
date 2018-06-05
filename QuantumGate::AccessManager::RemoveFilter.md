Removes an IP filter from the instance.

### Signature

```cpp
const Result RemoveFilter(const IPFilterID filterid, const IPFilterType type) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `filterid` | The filter ID of the filter. This is returned when the filter is added. |
| `type` | The type of the filter. See [`QuantumGate::IPFilterType`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate-Types) for details. |

### Return values

Returns a [`QuantumGate::Result`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Result) object equal to one of the following `QuantumGate::ResultCode`s:

| Value | Description |
| --- | --- |
| `QuantumGate::ResultCode::Succeeded` | The operation succeeded. |
| `QuantumGate::ResultCode::Failed` | The operation failed. |
| `QuantumGate::ResultCode::FailedInvalidArgument` | The operation failed because an invalid argument was passed through. |
