Welcome to the Tuna.Revit.Extensions wiki!
# Material
```C#
document.NewTransaction(()=>
{
    //todo
})
```

# 外观（Appearance）
## 外观颜色（GetAppearanceColor）
>获取材质的外观颜色
``` C#
//Get generic material appearance color
Material material;
Color appearanceColor=material.GetAppearanceColor();
```

>设置材质的外观颜色
``` C#
//Set material appearance color
Material material;
Color redColor;
material.SetAppearanceColor(redColor);
```

