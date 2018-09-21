Checks whether the IP address is in a multicast address space. Multicast address spaces include:

- `224.0.0.0/4`
- `ff00::/8`

### Signature

```cpp
constexpr const bool IsMulticast() const noexcept;
```

### Return values

Returns `true` if the IP address is in a multicast address space, otherwise `false`.