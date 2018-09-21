Checks whether the IP address is in a reserved address space. Reserved address spaces include:

- `240.0.0.0/4` (Future use)

### Signature

```cpp
constexpr const bool IsReserved() const noexcept;
```

### Return values

Returns `true` if the IP address is in a reserved address space, otherwise `false`.