Checks whether the IP address is a class A address.

### Signature

```cpp
static constexpr const IPAddress AnyIPv4() noexcept;
```

### Return values

Returns `true` if the IP address is a class A address, otherwise `false`. If the first bit of an IPv4 address is `0`, this means that the address is part of class A. This means that any address from `0.0.0.0` to `127.255.255.255` is in class A.