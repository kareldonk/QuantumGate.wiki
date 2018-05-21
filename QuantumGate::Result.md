Many functions in the QuantumGate API return a `QuantumGate::Result` object which is currently a typedef for `std::error_code`. As such, it can be used just like `std::error_code` would.

### Helper functions

There's one helper function to assist with using this type:

```cpp
ResultCode QuantumGate::GetResultCode(const Result& result) noexcept;
```

Use this function to convert a `QuantumGate::Result` into a `QuantumGate::ResultCode`.

