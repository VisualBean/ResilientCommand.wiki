Most features can be configured and/or disabled through the configuration.  
Configuration is injected in the constructor.

### Example
``` csharp
class BasicCommand : ResilientCommand<string>
{
    public BasicCommand() : base(
        configuration: CommandConfiguration.CreateConfiguration(
            config => 
            {
                // all config is here.
            }))
    {
    }
    
    protected override Task<string> RunAsync(CancellationToken cancellationToken)
    {
        return Task.FromResult("MyCommand");
    }
}
```
