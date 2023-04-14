## By Type
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements<Wall>();

of course , you can
```
## By Category
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(BuiltInCategory.Walls);
```

``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(Tuna.Revit.Extension.Constants.Door);
```
## ByFilter
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(new ElementClassFilter(typeof(Wall)));
```