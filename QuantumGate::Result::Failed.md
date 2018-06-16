Returns whether the operation failed or executes a lambda function in case the operation failed depending on the overload used.

### Signature

```cpp
constexpr const bool Failed() const noexcept;
```
```cpp
template<typename F>
void Failed(F&& function) const noexcept;
```

### Parameters

| Name | Description |
| --- | --- |
| `function` | The function to execute when failed. This function should accept either one parameter or none. When the function accepts one parameter it should be a reference to a `QuantumGate::Result` object. |

### Return values

The overload returning a `bool` will return `true` when the operation failed and thus contains an error and no value, and `false` when it contains no error and has a value (for results containing a value).

### Example

```cpp
Result<int> FunctionReturningAResult()
{
    return QuantumGate::ResultCode::Failed;
}

// First example
auto result = FunctionReturningAResult();
if (result.Failed())
{
    // Failed
}

// Second example executes a lambda when failed
if (FunctionReturningAResult().Failed([]()
{
    // Failed
});

// Third example executes a lambda when failed
// passing in a reference to the result
if (FunctionReturningAResult().Failed([](auto& result)
{
    std::cout << result;
});
```