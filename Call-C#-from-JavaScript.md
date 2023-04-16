# VueCallableMethod
You can expose functions which accepts a single parameter in classes which implements `IVueModel` as an API. The following sample class which make VueSync system expose the method as `/__vuesync/NC.WebEngine.Core.Editor.EditorVueModel/call/SavePart` POST endpoint:

```csharp
public class EditableCollectionVueModel : IVueModel
{
    private ContentService contentService;

    [VueCallableMethod]
    public ContentPage CreatePage( string baseUrl )
    {
        return contentService.CreatePage( baseUrl );
    }

    public void OnPostback(HttpContext ctx)
    {
        contentService = ctx.RequestServices.GetRequiredService<ContentService>();
    }

    public void OnCreated(HttpContext ctx)
    {
    }

}
```

# Why not expose all services?

The idea of exposing Services as API is tempting and very trivial to do since we already did it with VueCallableMethod.

However, we decided that it could lead to a pitfall where we lost track of which services are being used by which page. By making sure we have one C# model per page, we can ensure that all the business logic for all pages is handled by the C# model and not on JavaScript and we know exactly where to look for problems when we needed to.