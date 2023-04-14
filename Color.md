
``` C#
using Tuna.Revit.Extension

public class Command
{
    public void Execute()
    {
        color.ConvertToHTML();
    }
}
```

``` C#
using Tuna.Revit.Extension

public class Command
{
    public void Execute()
    {
         color.ConverterToRevitColor(color);
    }
}
```

``` C#
using Tuna.Revit.Extension

public class Command
{
    public void Execute()
    {
        color.EqualTo(color);
    }
}
```