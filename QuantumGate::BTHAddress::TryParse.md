Attempts to parse a Bluetooth address from a string.

### Signature

```cpp
static bool TryParse(const WChar* addr_str, BTHAddress& addr) noexcept;
```
```cpp
static bool TryParse(const String& addr_str, BTHAddress& addr) noexcept;
```
```cpp
static bool TryParse(const BinaryBTHAddress& bin_addr, BTHAddress& addr) noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `addr_str` | The Bluetooth address in string format. |
| `bin_addr` | A [`QuantumGate::BinaryBTHAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BinaryBTHAddress) containing the Bluetooth address. |
| `addr` | The [`QuantumGate::BTHAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::BTHAddress) object to store the parsed value in. |

### Return values

Returns `true` if the operation succeeded, otherwise `false`. Upon successful completion the parsed address will be stored in the `addr` parameter.