# VueSync 
VueSync is our unique approach to adding interactivity to Web Pages and creating Web applications.

When we tried Blazor Server, we are very spoiled from being able to use C# everywhere and the fact that we do not have to create any API endpoints for clients. But we are not satisfied that all tiny DOM changes require a round-trip to the server

So we came up with the idea of [VueZor](https://github.com/nantcom/vuezor) - where we can create Blazor Server with the ability to update DOM with Vue but still retain the ability for all logic to happen on Server Side (even bind v-on:click to Server Side C# Method!)

VueSync iterates on that idea to make it run off normal HTTP Requests and no dependency on Blazor

## What VueSync does?
Consider this sample class which implements the `IVueModel` interface:

```csharp
public class HomeModel : IVueModel
{
    public int Counter { get; set; } = 1;

    [VueSyncMethod(
        RequiredProperties = new[] { "Counter" },
        MutatedProperties = new[] {"Counter" })]
    public void Increment()
    {
        this.Counter++;
    }

    public void OnCreated(HttpContext ctx)
    {
        this.Counter = 0;
    }

    public void OnPostback(HttpContext ctx)
    {
    }
}
```

🟩 Expose instance method `Increment` as `/__vuesync/NameSpace.HomeModel/sync/Increment` endpoint

🟩 Generate Vue Data Model class (see [Vue QuickStart](https://vuejs.org/guide/quick-start.html#using-vue-from-cdn)) which also exposes `Increment` method. So you can use `v-on:click="Increment"` to call the Increment Method defined on the `HomeModel` class 

🟩 The generated Vue Data Model gets injected into the page which will be sent to Browser automatically.

🟩 The generated `Increment` Vue method will serialize the current state of the client-side data model (containing only the `Counter` property as
specified by `VueSyncMethod` Attribute) and HTTP POST to the generated endpoint

🟩 Handler on the server side will then load the state into *new* instance of `HomeModel` and call the `Increment` method.

🟩 After the method was called, the mutated state of `HomeModel` will be sent back to the client. And Vue will update UI and bindings accordingly.


As you can see, the DOM update is entirely done in Browser, the state remains in Browser but C# logic can happen on Server and Server remains stateless as it should be.

The only imperfections remaining is we still have to attach the `VueSyncMethod` attribute and also specify required/mutated properties - we hope to make this automatic using SourceGen in the future.