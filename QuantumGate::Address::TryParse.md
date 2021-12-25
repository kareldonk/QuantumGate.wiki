Attempts to parse an address from a string.

### Signature

```cpp
static bool TryParse(const WChar* addr_str, Address& addr) noexcept;
```
```cpp
static bool TryParse(const String& addr_str, Address& addr) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `addr_str` | The address in string format. |
| `addr` | The [`QuantumGate::Address`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Address) object to store the parsed value in. |

### Return values

Returns `true` if the operation succeeded, otherwise `false`. Upon successful completion the parsed address will be stored in the `addr` parameter.