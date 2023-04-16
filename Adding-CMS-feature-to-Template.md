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

![image](https://user-images.githubusercontent.com/7698652/232281200-d4ef5787-40fd-4b57-8d8a-3dced38a3938.png)

![image](https://user-images.githubusercontent.com/7698652/232280922-a137abfb-c902-4bcd-86fb-c5d5b3c4fbc6.png)

When the page is served to visitor, `innerHTML` of the specified element will be replaced with content stored in the database. See [InjectContentPostProcessor](https://github.com/nantcom/webengine/blob/master/Core/Content/InjectContentPostProcessor.cs)

## Notes about editing:
* there is no "toolbar" and the user is not expected to add any text styles to the design. Try to keep the ContentPart into smaller blocks, preferably just one HTML Tag in order to preserve the design.

* using `CTRL+B` to make a bold text is still possible since it was handled by the browser and advanced users can also use F12 Developer tool to modify HTML code directly, this is intentional.

* When saving changes, the engine will create a new row of `ContentPart` in the database - this allows versioning. However, to ensure that we are not creating too many versions, multiple changes from the same page load will always update the same version.

# List of Pages under the same root URL (such as Blog List and Blog Post)
There will be a case when you want to make the "List Page" or "Collection" inside another Page. For example, if you are creating a "Blog" page that lists all Blog posts or part of Home page which shows 5 of the latest blog items.

In this case, we can use `Model.ContentService.GetPagesUnder` to find the pages under the specified URL. For the content of pages loaded in this manner, add `ncweb-contentpageid` in addition to `ncweb-contentpart` to specify Id of the page that hosts the content part.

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

# Allow Images to be changed
## Images in `<img>` tag
Add `ncweb-editableimage` to allow the image to be changed. When users click on the images marked with this attribute, they will be asked to upload a new replacement image and there is a built-in cropping tool based on [Croppie](http://foliotek.github.io/Croppie/). 

```html
<img src="assets/img/posts/post01.jpg" alt=""
        ncweb-editableimage="images/blog/@(page.Id)/carousel.png" >
```
The value of `ncweb-editableimage` is the path under `wwwroot` where the updated image will be stored. The replacement image will be cropped to the same size as the original image and will be saved as PNG. It is advisable to always specify the path with .png extension. Images will be automatically converted to WEBP or JPG when processed by the engine in the future.

Please note that you need to specify `src` attribute, this will serve as the default image.

## Background images
Add `ncweb-editablebackground` to allow the background image to be changed. The editor will add a small button to let the user select a new replacement image. The replacement image is uploaded as-is without cropping.

```html
<!-- BG Image -->
<div class="bg-image"
        ncweb-editablebackground="/images/home/pricing.png"
        style="background-image: url('assets/img/photos/photograph_bg02.jpg')"></div>
```

Please note that you need to specify `background-image` in the style attribute as well, this will serve as the default image.

## Quirks
* Even though the path does not prefix with `/` (such as: **img/post01.jpg**, which would mean the browser would request `/blog/img/post01.jpg` if the URL of the page is /blog/post1) - the engine will always output path prefix with `/` to make sure we are referring to the correct image. 

* For background images, if the path is `.png` but the user chose to upload a `.jpg` file, the file will still be saved with a `.png` extension when uploaded. This is intentional and the engine will automatically convert all images to webp in the future. 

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

# Block Editing
On the pages where the full content of the page can be edited, such as Blog or News, it is more desirable to use Block Style Editor instead of directly editing the HTML content. This can be done by adding `ncweb-blockcontent` to specify that the element will host the block editor as well as full-page content.

The editor we use is [Editor.js](https://github.com/editor-js) with the following tools:
* [ColorPlugin](https://www.npmjs.com/package/editorjs-text-color-plugin)
* [Table](https://github.com/4rw44z/editorjs-table)
* [Image](https://github.com/editor-js/image)
* [CodeFlask](https://github.com/kazzkiq/CodeFlask#usage)

```cshtml
<!-- Post / Single -->
<article class="post single">
    <span class="date text-muted">
        @(Model.ContentPage.Created.ToString("d MMMM yyyy"))
    </span>
    <h1 class="post-title"
        ncweb-contentpart="Title">
        Road to success
    </h1>

    <div class="post-content"
         ncweb-blockcontent>
    </div>

</article>
```
![image](https://user-images.githubusercontent.com/7698652/232077978-875ccf23-d1cb-430d-92e8-35091dae9648.png)