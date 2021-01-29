`CommandKey` is a way for the `ResilientCommand` to both cache circuitbreakers, but also helps with cachekeys and groupings in general.  

_Note: If no `CommandKey` is supplied, it defaults to `GetType().Name` which is the inheriting class' name._