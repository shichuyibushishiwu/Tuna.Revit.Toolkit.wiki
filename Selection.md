# Select Object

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

``` C#
SelectionResult<IList<Reference>> result=uiDocument.SelectObjecst(Autodesk.Revit.UI.Selection.ObjectType.Element);
if(result.Successed)
{
    IList<Reference> references = result.Value;
}
```