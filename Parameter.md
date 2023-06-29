> 关于本篇章的介绍
## 通过Id获取参数(Get parameter by parameter element id )
``` C#
Parameter parameter = element.GetParameter(new ElementId(-122344));

```
当然也可以使用扩展库内置对象进行获取
``` C#
Parameter parameter = element.GetParameter(Constants.BuiltInParameters.View.Name);

```
## Get parameter value
``` C#
int value= element.GetParameterValue<int>("Width");

```

## Set Parameter Value
``` C#
element.SetParameterValue<int>("Width",10);

```