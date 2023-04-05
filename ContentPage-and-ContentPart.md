# ContentPage
Each Page served by NC WebEngine has an associated instance of `ContentPage`. When the site is just starting up, pages defined in `ContentModule.StandardPages` in `appsettings.json` will get created.

For example, the following system will make the system generate Home Page at "/" using `/Views/Home.cshtml` razor template.

```json
"ContentModule": {
    "SiteTitle": "NantCom",
    "StandardPages": [
      {
        "Url": "/",
        "View": "Home",
        "Title": "Home"
      }
    ]
}
```

# ContentPart
Inside each page, define the location where the content can be changed using `ncweb-contentpart` attribute and specify a name for that piece of content as following example:

```html
<div class="v-center container-fluid container-custom">
    <h1 class="display-1 mb-40"
        ncweb-contentpart="Title">
        We are agency
    </h1>
    <div class="btn-group" data-local-scroll
            ncweb-contentpart="Buttons">
        <a class="btn btn-primary">
            Our portfolio
        </a>
        <a href="#about" class="btn btn-secondary">About Us</a>
    </div>
</div>
```

When the page is served to visitor, `innerHTML` of the specified element will be replaced with content stored in the database. See [InjectContentPostProcessor](https://github.com/nantcom/webengine/blob/master/Core/Content/InjectContentPostProcessor.cs)

NOTE: Each modification will always create a new row of ContentPart in the database. This allows versioning of the ContentPart.