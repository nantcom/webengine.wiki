# Images in `<img>` tag

![msedge_VLJnDTJHVq](https://user-images.githubusercontent.com/7698652/232300736-828358d3-5326-429c-959c-ff44b55128ea.gif)

Add `ncweb-editableimage` to allow the image to be changed. When users click on the images marked with this attribute, they will be asked to upload a new replacement image and there is a built-in cropping tool based on [Croppie](http://foliotek.github.io/Croppie/). 

```html
<img src="assets/img/posts/post01.jpg" alt=""
        ncweb-editableimage="images/blog/@(page.Id)/carousel.png" >
```
The value of `ncweb-editableimage` is the path under `wwwroot` where the updated image will be stored. The replacement image will be cropped to the same size as the original image and will be saved as PNG. It is advisable to always specify the path with .png extension. Images will be automatically converted to WEBP or JPG when processed by the engine in the future.

Please note that you need to specify `src` attribute, this will serve as the placeholder image.

## Options Attributes
* `optional` : Making the image optional. Post Processor will remove the image for visitors if the image file is not available but will be visible for Admins/Editor as a place to upload the image
* `nocrop` : Will skip the cropping process and use image as-is

## Img tags that is not visible in final render
In some templates, the `img` tag may be processed by the template script into the background or carousel and gets removed. To support this kind of template, use `ncweb-editableimage` on the container element, and on the `img` tag, use `ncweb-editableimage-placeholder` instead.

You can also combine `optional` with a placeholder to make the engine remove the whole block of elements. The following `div.ps-img` element will be removed from the HTML output if `img3.png` is not present.

```html
<div class="ps-img"
        ncweb-editableimage="images/portfolio/@(Model.ContentPage.Id)/img3.png"
        nocrop optional>
    <div class="ps-img-mask">
        <div class="inside"></div>
    </div>
    <img src="https://via.placeholder.com/1280X720"
                ncweb-editableimage-placeholder alt="">
</div>
```


# Background images
![msedge_2wgi9JKcLH](https://user-images.githubusercontent.com/7698652/232300891-cb621bae-d706-4dd5-97ee-7234566c3db6.gif)

Add `ncweb-editablebackground` to allow the background image to be changed. The editor will add a small button to let the user select a new replacement image. The replacement image is uploaded as-is without cropping.

```html
<!-- BG Image -->
<div class="bg-image"
        ncweb-editablebackground="/images/home/pricing.png"
        style="background-image: url('assets/img/photos/photograph_bg02.jpg')"></div>
```

Please note that you need to specify `background-image` in the style attribute as well, this will serve as the default image.

# Quirks
* Even though the path does not prefix with `/` (such as: **img/post01.jpg**, which would mean the browser would request `/blog/img/post01.jpg` if the URL of the page is /blog/post1) - the engine will always output path prefix with `/` to make sure we are referring to the correct image. 

* For background images, if the path is `.png` but the user chose to upload a `.jpg` file, the file will still be saved with a `.png` extension when uploaded. This is intentional and the engine will automatically convert all images to webp in the future. 

