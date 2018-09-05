Returns a reference to the value. This function doesn't first check if there is a value stored in the result object; use `Succeeded()` or `HasValue()` to check before using the value.

### Signature

```cpp
T& GetValue() noexcept;
```
```cpp
const T& GetValue() const noexcept;
```
```cpp
T&& GetValue() noexcept;
```
```cpp
const T&& GetValue() const noexcept;
```

### Return values

Returns a reference to the value stored in the result object.