# 颜色（Color）
## Revit颜色转HTML颜色（Revit Color To HTML）
>讲颜色转换为Html字符串颜色表现形式
``` C#
//Convert to html
string color = color.ConvertToHTML();
```
## 系统颜色转Revit颜色（Drawing Color To Revit Color）
>将系统颜色类转换为Revit的颜色类
``` C#
// System drawing color convet to revit color
Autodesk.Revit.DB.Color color = color.ConvertToRevitColor();
```
## Revit颜色比较（Revit Color Equality）
>确认两个Revit颜色是否相同，相同则返回true，反之返回false
``` C#
//Check value is equal between two Revit Color
color.EqualTo(color);
```