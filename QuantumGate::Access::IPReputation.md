`QuantumGate::Access::IPReputation` is a `struct` that contains details about the reputation of an IP address.

### Definition

```cpp
struct IPReputation
{
    struct ScoreLimits
    {
        static constexpr const Int16 Minimum{ -3000 };
        static constexpr const Int16 Base{ 0 };
        static constexpr const Int16 Maximum{ 100 };
    };

    IPAddress Address;
    Int16 Score{ ScoreLimits::Minimum };
    std::optional<Time> LastUpdateTime;
};
```

### Member variables

| Name | Description |
| --- | --- |
| `Address` | The [`QuantumGate::IPAddress`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::IPAddress) of the reputation. |
| `Score` | The reputation score. This should be a number between `IPReputation::ScoreLimits::Minimum` and `IPReputation::ScoreLimits::Maximum`. An acceptable reputation score lies between `IPReputation::ScoreLimits::Base` and `IPReputation::ScoreLimits::Maximum`. |
| `LastUpdateTime` | An optional `QuantumGate::Time` value indicating when the reputation score was last updated. |
