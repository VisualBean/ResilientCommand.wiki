**Enabled by default**    

The timeout makes sure to cancel the current execution if we pass the timeout limit.  

### Configuration - defaults
``` csharp
CommandConfiguration.CreateConfiguration(
config =>
{
    config.ExecutionTimeoutSettings = new ExecutionTimeoutSettings(
    isEnabled: true,
    executionTimeoutInMiliseconds: 10000);
});
```