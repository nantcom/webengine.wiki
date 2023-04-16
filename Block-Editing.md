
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