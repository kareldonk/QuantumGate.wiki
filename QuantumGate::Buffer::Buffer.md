Constructs a `QuantumGate::Buffer` object. 

### Signature

```cpp
Buffer() noexcept;
```
```cpp
Buffer(VectorType&& buffer) noexcept;
```
```cpp
Buffer(const Size size);
```
```cpp
Buffer(const Byte* data, const Size data_size);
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