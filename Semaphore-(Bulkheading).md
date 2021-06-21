**Enabled by default** - Cannot be disabled, currently 

The semaphore enables us to limit the amount of parallisme that command can have at any given point.  
The semaphore is controlled through the `MaxParallelism` integer in `CommandConfiguration`.  
_Note: Semaphores work per `CommandKey`._  

### Configuration - defaults
``` csharp
CommandConfiguration.CreateConfiguration(
config =>
{
    config.MaxParallelism = 10;
    config.IsEnabled = true;
});
```