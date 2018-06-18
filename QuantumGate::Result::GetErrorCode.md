Returns the error code.

### Signature

```cpp
constexpr int GetErrorCode() const noexcept;
```

### Return values

Returns an integer value with the error code stored in the result. Upon success the error code will be equal to `static_cast<int>(ResultCode::Succeeded)` or zero. Any other non-zero value indicates a failure.