# VueSync 
VueSync is our unique approach to adding interactivity to Web Pages and creating Web applications. The idea is:

* For each page (URL), you have a C# model which handles all logic on that page on the Server side
* You use Vue to add interactivity features to the page, such as data-binding and list rendering.
* Browser sync model state back to the server as needed when calling functions that mutate the state.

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

🟩 Expose instance method `Increment` as `/__vuesync/NameSpace.HomeModel/sync/Increment` HTTP POST endpoint

🟩 Vue Data Model class (see [Vue QuickStart](https://vuejs.org/guide/quick-start.html#using-vue-from-cdn)) is generated on the Client-side which also exposes the `Increment` method. So you can use `v-on:click="Increment"` to call the Increment Method defined on the `HomeModel` class 

🟩 The generated `Increment` Vue method will serialize the current state of the client-side data model (containing only the `Counter` property as specified by `VueSyncMethod` Attribute) and HTTP POST to the generated endpoint

🟩 Handler on the server side will then load the state into *new* instance of `HomeModel` and call the `Increment` method. The mutated state of `HomeModel` will then get sent back to the client.

🟩 If you are using `{{Counter}}` in the View, Vue will update DOM accordingly.

As you can see, the DOM update is entirely done in Browser, the state remains in Browser but C# logic happens on Server while Server remains stateless.

## What about pure function? (function which does not mutate state)
This kind of functions are `VueSyncCallable` - see more on: [Call C# From JavaScript](https://github.com/nantcom/webengine/wiki/Call-C%23-from-JavaScript)

# Some Background on why we invented it
When we tried Blazor Server, we are very spoiled from being able to use C# everywhere and the fact that we do not have to create any API endpoints for clients. But we are not satisfied that all tiny DOM changes require a round-trip to the server

So we came up with the idea of [VueZor](https://github.com/nantcom/vuezor) - where we can create Blazor Server with the ability to update DOM with Vue but still retain the ability for all logic to happen on Server Side (even bind v-on:click to Server Side C# Method!)

VueSync iterates on that idea to make it run off normal HTTP Requests and no dependency on Blazor

The only imperfections remaining is we still have to attach the `VueSyncMethod` attribute and also specify required/mutated properties - we hope to make this automatic using SourceGen in the future.
