# 用户选择（Editing Selection）
##  选择单个构件(Select Object)
> 选取获取单个图元,此处返回自定义选择结果 SectionResult<T>；

> 当用户取消选择时（按下ESC），此方法会拦截错误，返回SectionResult，且其Value属性结果为空，且Succeeded属性结果为false；
``` C#
//Prompts the user to select one object , if the user cancels the operation (for example, through ESC), the method will return null. 
SelectionResult<Reference> result=uiDocument.SelectObject(Autodesk.Revit.UI.Selection.ObjectType.Element);
if(result.Successed)
{
    Reference reference = result.Value;
}
```


``` C#
Element element=uiDocument.SelectElement();
```

## 选择多个构件(Select Objects)
> 选取获取多个图元，并如上述单个选择扩展，拦截错误，返回指定结果；
``` C#
//Prompts the user to select multiple objects which pass a customer filter.
SelectionResult<IList<Reference>> result=uiDocument.SelectObjects(Autodesk.Revit.UI.Selection.ObjectType.Element);
if(result.Successed)
{
    IList<Reference> references = result.Value;
}
```