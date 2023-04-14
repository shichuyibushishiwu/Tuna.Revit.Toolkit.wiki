## Get parameter by parameter element id 
``` C#
Parameter parameter = element.GetParameter(new ElementId(-122344));

```
> used constants parameter
``` C#
Parameter parameter = element.GetParameter(Constants.BuiltInParameters.View.Name);

```
## Get parameter value
``` C#
int value= element.GetParameterValue<int>();

```

## Set Parameter Value
``` C#
element.SetParameterValue<int>(10);

```