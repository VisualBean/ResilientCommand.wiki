**Enabled by default**    

The circuit breaker works by looking at a rolling window of errors, and if we get above the configured `failureThreshold` we open the circuit for `durationMilliseconds` until we allow to try again.

### Configuration - defaults
```csharp
CommandConfiguration.CreateConfiguration(
config =>
{
    config.CircuitBreakerSettings = new CircuitBreakerSettings(
      isEnabled: true, 
      failureThreshhold: 0.5, 
      samplingDurationMilliseconds: 10000, 
      minimumThroughput: 20, 
      durationMiliseconds: 5000);
});
```