Constructs a `QuantumGate::Buffer` object. 

### Signature

```cpp
constexpr Buffer() noexcept;
```
```cpp
constexpr Buffer(VectorType&& buffer) noexcept;
```
```cpp
constexpr Buffer(const Size size);
```
```cpp
constexpr Buffer(const Byte* data, const Size data_size);
```

### Parameters

| Name | Description |
| --- | --- |
| `buffer` | The `Buffer::VectorType` object to move the contents from. |
| `size` | The size in bytes of memory to allocate for the buffer.  |
| `data` | A pointer to the bytes to copy from.  |
| `data_size` | The number of `Byte`s the `data` pointer points to. |


### Exceptions

Some overloads may throw exceptions when memory allocation fails.