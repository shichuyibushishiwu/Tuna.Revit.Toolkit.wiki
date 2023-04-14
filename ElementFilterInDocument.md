## By Type
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements<Wall>();
```

``` C#
IEnumerable<Wall> elements=document.GetElements<Wall>(w=>w.Name=="100");
```

Of course , the method support spatial element and spatial element tag ,such as following
* Autodesk.Revit.DB.Architechure.Room
* Autodesk.Revit.DB.Architechure.RoomTag

``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements<Room>();
```
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements<RoomTag>();
```



## By Category
### Input BuiltInCategory
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(BuiltInCategory.Walls);
```
### Input ElementId
In current package , you can used constants like [BuiltInCategories](https://github.com/shichuyibushishiwu/Tuna.Revit.Extensions/wiki/BuiltInCategories)
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(Tuna.Revit.Extension.Constants.BuiltInCategories.Door);
```
## ByFilter
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(new ElementClassFilter(typeof(Wall)));
```