# Select Object
> 选取获取单个图元,此处返回自定义选择结果 SectionResult<T>，当用户取消选择时（按下ESC），此方法返回结果为空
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

# Select Objects
> 选取获取多个图元
``` C#
//Prompts the user to select multiple objects which pass a customer filter.
SelectionResult<IList<Reference>> result=uiDocument.SelectObjects(Autodesk.Revit.UI.Selection.ObjectType.Element);
if(result.Successed)
{
    IList<Reference> references = result.Value;
}
```