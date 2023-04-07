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

# ContentPage from Another ContentPage
There will be a case when you want to include ContentPage in another ContentPage. This is when you want to make the "List" Page. For example, if you are creating a "Blog" page that lists all Blog Entries.

In this case, we can use `Model.ContentService.GetPagesUnder` to find the pages under the specified URL. For the content, in addition to `ncweb-contentpart` add `ncweb-contentpageid` to specify Id of pages that hosts the content part.

```html
@foreach (var page in this.Model.ContentService.GetPagesUnder( "/blog"))
{
    <div class="carousel-item">
        <article class="post item">
            <div class="post-image">
                <img src="assets/img/posts/post01.jpg" alt=""
                        ncweb-editableimage="images/blog/@(page.Id)/carousel.png" >
            </div>
            <div class="post-content">
                <span class="date text-muted">
                    @(page.Created.ToString("dd MMMM yyyy"))
                </span>
                <h4>
                    <a href="@(page.Url)"
                        ncweb-contentpageid="@(page.Id)"
                        ncweb-contentpart="Title">
                        Road to success
                    </a>
                </h4>
                <p ncweb-contentpageid="@(page.Id)"
                    ncweb-contentpart="Intro">
                    Molestie sit amet lectus non commodo. Praesent in dignissim lectus, eu suscipit diam. Donec vitae turpis dictum...
                </p>
                <a href="@(page.Url)" class="btn btn-primary btn-sm">
                    Read more
                </a>
            </div>
            <ul class="post-meta">
                <li ncweb-contentpageid="@(page.Id)"
                    ncweb-contentpart="Tags">
                    <i class="li-usb1"></i>
                    <a href="#">Sport</a>, <a href="#">Motivation</a>
                </li>
                <li>
                    <i class="li-feedback"></i>
                    - feedback
                </li>
            </ul>
        </article>
    </div>
}
```

# Adding ContentPage to the list
Now you have a "List" Page, it is normal to be able to add more pages to this list. Add `ncweb-editablecollection="/{base url}"` into the outer element which hosts the list and add `ncweb-collectionitem` to each items in the list.

```cshtml
<div class="container"
     ncweb-editablecollection="/blog">

     @foreach (var page in this.Model.ContentService.GetPagesUnder( "/blog"))
     {
         <div class="carousel-item"
              ncweb-collectionitem>
              ...
         </div>
     }
</div>
```