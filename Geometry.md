# 图形（Geometry）
> 本章节主要包含对图形的各种快捷操作以及对临时图元的支持

## 临时图元(Transient Element)
> 用于临时展示想要看到的图元

>Creates geometry of transient (temporary) element for application display which will not be saved with the model.
```C#
//展示一个临时显示的点
document.TransientDisplay(Point.Create(new XYZ(10,10,10)));

//展示一根临时显示的线，并通过Id指定线样式
var gs = document.GetElements<GraphicsStyle>().FirstOrDefault(g => g.Name == "Test");
document.TransientDisplay(Line.CreateBound(XYZ.Zero, XYZ.Zero + new XYZ(20, 20, 20)), gs.Id);
```

