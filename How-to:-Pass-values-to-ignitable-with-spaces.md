# Issue
You need to pass some parameter with spaces to an Ignitable (example a file path with spaces)
# Resolution
Use double comma to wrap your parameter.
### Example
```
> java <mycommand-package>.myCommand -myArg:true -myArg2:23 -myPath:"/my host/location/what ever" -mydouble:22.3
``` 
> When the parser receives parameter `myPath` the value doesn't have the `"` symbol.