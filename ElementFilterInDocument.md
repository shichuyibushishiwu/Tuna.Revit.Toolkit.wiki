## By Type
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements<Wall>();
```
Of course , the method support specit element and speit element tag ,such as follwing
* Autodesk.Revit.DB.Architechure.Room
* Autodesk.Revit.DB.Architechure.RoomTag

``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements<Room>();
```

## By Category
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(BuiltInCategory.Walls);
```

``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(Tuna.Revit.Extension.Constants.BuiltInCategories.Door);
```
## ByFilter
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(new ElementClassFilter(typeof(Wall)));
```