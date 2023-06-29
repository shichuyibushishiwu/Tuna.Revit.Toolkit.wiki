# # 选择过滤器（SelectionFilter） 

## 默认选择过滤器（Default Selection Filter）
> 使用该选择过滤器可以按自定义条件进行选取时的过滤，具体使用代码范例如下：
``` C#
Selection selection=uiDocument.Selection;
//选取时仅选取名字中含“1”的构件
DefaultSelectionFilter defaultFilter=DefaultSelectionFilter(x=>x.Name.Contains("1"));
var result=selection.PickObject(ObjectType.Element, defaultFilter);
```

## 图元类选择过滤器（Element Selection Filter）
>  功能：可指定构件类及自定义条件，进行选择过滤，且该类预设有构件楼层过滤：
``` C#
Selection selection=uiDocument.Selection;
//定义选取构件的楼层
IEnumerable<ElementId> levelIds = new List<ElementId>(){ firstFloorLevel };
//选取时仅选取墙体
ElementSelectionFilter wallFilter=new ElementSelectionFilter<Wall>();
//选取时仅选取指定条件下的墙体
ElementSelectionFilter wallFilter=new ElementSelectionFilter<Wall>(x=>x.Name.Contains("1"));
//选择时仅选取楼层在首层且名字中含“1”的墙体
ElementSelectionFilter wallFilter=new ElementSelectionFilter<Wall>(levelIds,x=>x.Name.Contains("1"));
var result=selection.PickObject(ObjectType.Element, wallFilter);
```



## 几何选择过滤器（Geometry Selection Filter）
> 功能：可指定选取几何的类型，可指定选取特定条件下的几何图元，可指定选取特定构件中的几何图元：
``` C#
Selection selection=uiDocument.Selection;
//选择时仅选取指定ID为“835698”的墙体中的平面
GeometrySelectionFilterwallFilter wallPlanarFacesFilter=new GeometrySelectionFilter<PlanarFace>(doc,BuiltInCategory.OST_Walls,new List<ElementId>() { new ElementId(835698) });
var result=selection.PickObject(ObjectType.Face, wallPlanarFacesFilter);
```


## 链接文件图元选择过滤器（RevitLink Element Filter）
> 功能：可限制仅在指定的链接模型中进行选取，并可指定构件类别：
``` C#
Selection selection=uiDocument.Selection;
//选择时仅选取链接文件中的墙体
RevitLinkElementFilter linkWallFilter=new RevitLinkElementFilter<Wall>()；
var result=selection.PickObject(ObjectType.LinkedElement, linkWallFilter);
```

## 链接文件几何选择过滤器（RevitLink Geometry Filter）
> 功能：在链接模型中选取可指定几何类型、指定自定义条件及指定几何图元参照的构件：
``` C#
Selection selection=uiDocument.Selection;
//选择时仅选取链接文件中的面
RevitLinkGeometryFilter linkFaceFilter=new RevitLinkGeometryFilter<Face>()；
var result=selection.PickObject(ObjectType.LinkedElement, linkFaceFilter);
