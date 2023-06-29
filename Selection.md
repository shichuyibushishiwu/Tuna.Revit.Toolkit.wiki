# Select Object
> 选取获取单个图元,此处返回自定义选择结果 SectionResult<T>
``` C#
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
SelectionResult<IList<Reference>> result=uiDocument.SelectObjects(Autodesk.Revit.UI.Selection.ObjectType.Element);
if(result.Successed)
{
    IList<Reference> references = result.Value;
}
```