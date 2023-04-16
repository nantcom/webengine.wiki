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

# ContentPart : Part of the page that can be modified
![image](https://user-images.githubusercontent.com/7698652/232305492-64ea7cf0-06ce-4d42-a09c-12a2c0334264.gif)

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

## Issues with Clickable Elements
Elements that can be clicked such as Links will have a specific issue with Editing. The issue being the "Space" key was handled by Browser and the user cannot type in Space. If you have an element with this space issue, add `spaceissue` attribute to implement the workaround.

```cshtml
<h4>
    <a href="@(page.Url)" spaceissue
        ncweb-contentpageid="@(page.Id)"
        ncweb-contentpart="Title">
        Road to success
    </a>
</h4>
```

## Notes about editing:
* there is no "toolbar" and the user is not expected to add any text styles to the design. Try to keep the ContentPart into smaller blocks, preferably just one HTML Tag in order to preserve the design.

* using `CTRL+B` to make a bold text is still possible since it was handled by the browser and advanced users can also use F12 Developer tool to modify HTML code directly, this is intentional.

* When saving changes, the engine will create a new row of `ContentPart` in the database - this allows versioning. However, to ensure that we are not creating too many versions, multiple changes from the same page load will always update the same version.

# Create "Blog List" or "Portfolio"
There will be a case when you want to make the "List Page" or "Collection" inside another Page. For example, if you are creating a "Blog" page that lists all Blog posts or part of Home page which shows 5 of the latest blog items.

In this case, we can use `Model.ContentService.GetPagesUnder` to find the pages under the specified URL. To display contents of pages loaded in this manner, add `ncweb-contentpageid` in addition to `ncweb-contentpart` to specify Id of the page that hosts the content part.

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
        </article>
    </div>
}
```

![image](https://user-images.githubusercontent.com/7698652/232280748-6907f7c6-6cd9-4ae2-bcb9-562dd3ad502e.png)

# Change the Created Date of the List Item
You can make the template support changing the Page Create date by adding `ncweb-itemdate` attribute. The value of `ncb-itemdate` must be the current value of the Page's `Create` Property.

In order to match the template's view of the create date, specify the same date format in `ncweb-itemdateformat` - the editor will replace the contents of the HTML element with a new value formatted by the server using the specified date format.

```cshtml
<div class="carousel-item" ncweb-collectionitem itemid="@(page.Id)">
    <article class="post item">
        <div class="post-image">
            <img src="assets/img/posts/post01.jpg" alt=""
                    ncweb-editableimage="images/blog/@(page.Id)/carousel.png">
        </div>
        <div class="post-content">
            <div class="date text-muted"
                    ncweb-itemdate="@(page.Created.ToUnixTimeMilliseconds())"
                    ncweb-itemdateformat="dd MMMM yyyy">
                @(page.Created.ToString("dd MMMM yyyy"))
            </div>
            ...
        </div>
    </article>
</div>
```
![image](https://user-images.githubusercontent.com/7698652/232298975-e433052f-5a34-4052-870b-9ebcbd9fa510.png)


# Create a new Page in a List and Remove Page from a List
Now you have a "List" of Pages, it is normal to be able to add more pages to this list. Add `ncweb-editablecollection="/{base url}"` into the outer element which hosts the list and add `ncweb-collectionitem` to each items in the list. This will make the engine add "Create Page" and "Delete Page" button into the list. `itemid` attribute is required to support Delete Page function.

```cshtml
<div class="container"
     ncweb-editablecollection="/blog">

     @foreach (var page in this.Model.ContentService.GetPagesUnder( "/blog"))
     {
         <div class="carousel-item"
              ncweb-collectionitem itemid="@(page.Id)">
              ...
         </div>
     }
</div>
```

![image](https://user-images.githubusercontent.com/7698652/232280681-744bb0e7-b87f-4837-866f-ad479aa97cac.png)

# More CMS Feature

* [Making Images Editable](https://github.com/nantcom/webengine/wiki/Changing-Images-in-the-Template)
* [Block Editing (For News and Blog Entries)](https://github.com/nantcom/webengine/wiki/Block-Editing)