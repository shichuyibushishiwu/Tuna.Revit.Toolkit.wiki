# 默认选择过滤器（Default Selection Filter）
> 使用该选择过滤器可以按自定义条件进行选取时的过滤，具体使用代码范例如下：
``` C#
DefaultSelectionFilter filter=DefaultSelectionFilter(Func<Element, bool> predicate = null)
var result=selection.pickobject(type,)
```

# 图元类选择过滤器（Element Selection Filter）
>  功能：可指定构件类及自定义条件，进行选择过滤，且该类预设有构件楼层过滤：


# 几何选择过滤器（Geometry Selection Filter）
> 功能：可指定选取几何的类型，可指定选取特定条件下的几何图元，可指定选取特定构件中的几何图元：


# 链接文件图元选择过滤器（RevitLink Element Filter）
> 功能：可限制仅在指定的链接模型中进行选取，并可指定选取满足自定义条件的构件：


# 链接文件几何选择过滤器（RevitLink Geometry Filter）
> 功能：在链接模型中选取可指定几何类型、指定自定义条件及指定几何图元参照的构件：
