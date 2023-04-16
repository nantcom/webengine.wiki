# VueCallableMethod
You can expose functions which accepts a single parameter in classes which implements `IVueModel` as an pesudo-API.

The following sample class will make VueSync system expose the method as `/__vuesync/NameSpace.EditorVueModel/call/CreatePage` POST endpoint and also generate `CreatePage` function on Vue Data Model Class. (i.e. you can use `v-on:click="CreatePage('/blog/)"` )
 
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

# Why not expose all Services?
The idea of exposing Services as API is tempting and very trivial to do since we already did it with VueCallableMethod. Moreover, we found that in many cases `IVueModel` is used solely for proxying the call to Service. (This would be similar to what the ASP.NET MVC does for exposing C# Classes as endpoints)

However, we decided that it could lead to a pitfall where we lost track of which services are being used by which page. By making sure we have one C# model per page or one C# model which handle a small group of use-cases, we can ensure that all the business logic for all pages is handled by the C# model and not on JavaScript and We know exactly where to look for problems when we needed to.