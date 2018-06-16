Returns a reference to the underlying `std::vector` object with the buffer data.

### Signature

```cpp
constexpr VectorType& GetVector() noexcept;
```
```cpp
constexpr const VectorType& GetVector() const noexcept;
```

### Return values

Returns a reference to a `Buffer::VectorType` object containing the buffer data. The `Buffer::VectorType` type is a `typedef` for `std::vector` with specific template parameters. As such the `std::vector` API is available.