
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

using Tuna.Revit.Extension

public class Command
{
    public void Execute()
    {
         color.ConverterToRevitColor(color);
    }
}
```

using Tuna.Revit.Extension

public class Command
{
    public void Execute()
    {
        color.EqualTo(color);
    }
}
```