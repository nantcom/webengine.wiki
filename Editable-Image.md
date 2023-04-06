# How to make images "Editable"
Add `ncweb-editableimage` to allow the image to be changed.

```html
<img src="assets/img/posts/post01.jpg" alt=""
        ncweb-editableimage="images/blog/@(page.Id)/carousel.png" >
```

The value of `ncweb-editableimage` is the path under `wwwroot` where the updated image will be stored. The replacement image will be cropped to the same size as the original image using Cropper.js