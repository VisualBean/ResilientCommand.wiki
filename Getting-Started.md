Getting started is SUPER easy

## Step 1; 
Download the NuGet package here (link to come.)

## Step 2;
Either add your commands as singletons/scoped yourself or use the helper
``` csharp
services.AddResilientCommands(typeof(Startup));
```

The above will look through the assembly for all Resilient Commands.

## Step 3;
Inject or new them up yourself.