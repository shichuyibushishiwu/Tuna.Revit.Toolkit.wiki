## Get Elements By Type
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(typeof(Wall));
```

``` C#
//get elements
IEnumerable<Wall> walls=document.GetElements<Wall>();

//get element types
IEnumerable<WallType> wallTypes=document.GetElementTypes<WallType>();

//add predicate
IEnumerable<Wall> walls=document.GetElements<Wall>(w=>w.Name=="100");
```

Of course , the method support spatial element and spatial element tag ,such as following
* Autodesk.Revit.DB.Architecture.Room
* Autodesk.Revit.DB.Architecture.RoomTag
* Autodesk.Revit.DB.Area
* Autodesk.Revit.DB.AreaTag
* Autodesk.Revit.DB.Mechanical.Space
* Autodesk.Revit.DB.Mechanical.SpaceTag

``` C#
IEnumerable<Room> elements=document.GetElements<Room>();
```
``` C#
IEnumerable<RoomTag> elements=document.GetElements<RoomTag>();
```



## Get Elements By Category
### Input BuiltInCategory
``` C#
//get elements
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(BuiltInCategory.OST_Walls);

//get elementTypes
Autodesk.Revit.DB.FilteredElementCollector elementTypes=document.GetElementTypes(BuiltInCategory.OST_Walls);
```
### Input ElementId
In current package , you can used constants like [BuiltInCategories](https://github.com/shichuyibushishiwu/Tuna.Revit.Extensions/wiki/BuiltInCategories)
``` C#
//get elements
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(Tuna.Revit.Extension.Constants.BuiltInCategories.Door);

//get element types
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElementTypes(Tuna.Revit.Extension.Constants.BuiltInCategories.Door);
```
## Get Elements By Filter
``` C#
Autodesk.Revit.DB.FilteredElementCollector elements=document.GetElements(new ElementClassFilter(typeof(Wall)));
```
## Get Elements By FamilySymbol

## Get Elements By Level

## Get Elements By StructuralMaterial



