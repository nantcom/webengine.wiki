# 1) Settings in `appsettings.json`
For the engine to work correctly, `ContentModule` settings must be added to `appsettings.json` - Required attributes are:

* **SiteTitle** : Specify Site Title, which will be set onto `<title>` tag
* **StandardPages** : Specify list of initial pages that will be served by the engine. `View` is the name of cshtml files in **Views** folder and `Title` is the page title which will be appending to Site Title
* **PageLayouts** : Specify default view which will be used for pages that has URL starting with the specified key. in the following example, `/blog/blog-567899` will use `Block-Item.cshtml` as its view when served by the engine

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ContentModule": {
    "SiteTitle": "NantCom",
    "StandardPages": [
      {
        "Url": "/",
        "View": "Home",
        "Title": "Home"
      },
      {
        "Url": "/portfolio",
        "View": "Portfolio-List",
        "Title": "Portfolio"
      },
      {
        "Url": "/portfolio/portfolio1",
        "View": "Portfolio-Item",
        "Title": "Portfolio Item 1"
      },
      {
        "Url": "/blog",
        "View": "Blog-List",
        "Title": "Blog"
      },
      {
        "Url": "/blog/blog1",
        "View": "Blog-Item",
        "Title": "Blog Item 1"
      }
    ],
    "PageLayouts": {
      "/blog/": "Blog-Item",
      "/portfolio/": "Portfolio-Item"
    }

  },

  "AllowedHosts": "*"
}

```
# 2) Extract the template into `Views\Theme.cshtml`
**Common Codes** of the template which defines the overall look and feel for all pages in the template is called Theme in NC Webengine.

When you have the template files, extract the **common codes** of all template files into Theme.cshtml. Use `@RenderBody()` to specify where each of the pages should be rendered into the Theme file. Optionally, you can use `@RenderSection()` to make it possible to add multiple contents to the main Theme file.

```cshtml
<!DOCTYPE html>
<html lang="en">
<head>

    <!-- Google Web Fonts -->
    <link href="https://fonts.googleapis.com/css?family=Poppins:600,700" rel="stylesheet">

    <!-- CSS Styles -->
    <link rel="stylesheet" href="/assets/css/styles.css" />

    <!-- CSS Base -->
    <link id="theme" rel="stylesheet" href="/assets/css/themes/theme-orange.min.css" />

</head>
<body>
    <!-- Header -->
    <header id="header" class="dark">

        <!-- Logo -->
        <a href="/" class="logo">
            <img src="/assets/img/logo-light.svg" alt="">
        </a>

        <!-- Navigation -->
        <nav id="main-menu">
            <div class="nav-wrapper">
                @RenderSection("Menu")
            </div>
            <span class="selector"></span>
        </nav>
      
    </header>
    <!-- Header / End -->
    <!-- Content -->
    <div id="content">
        @RenderBody()

    </div>
    <!-- Content / End -->
    <!-- Footer -->
    <footer id="footer" class="dark bg-dark">
       ...
    </footer>

    ...
</body>
```

## Notes
* Always prefix assets with `/` to ensure it is referenced correctly
* Always prefix links with `/`
# 3) Create View for each page
View is what makes each page from the template different - for example, Blog Entry page and Home page have a similar look and feel but they display different content.

Put the "different content" in `Views\Home.cshtml` and `Views\Blog-Item.cshtml` as folloing example:

```cshtml
@using NC.WebEngine.Core.Content;
@using NC.WebEngine.ViewModels;
@using NC.WebEngine.Core;

@model ContentRenderModel

@{
    Layout = "Theme.cshtml";
}

@section Menu {

    <ul class="nav nav-primary">
        <li><a href="/"><i class="li-home"></i>Home</a></li>
        <li><a href="/blog"><i class="li-pen"></i>Blog</a></li>
    </ul>
}

<!-- This will replace RenderBody in Theme -->
<div class="container container-md">
    <!-- BG Side -->
    <div class="bg-side bg-left">
        <img src="/assets/img/items/glasses.png" alt="" class="mb-100">
        <img src="/assets/img/items/coffee.png" alt="">
    </div>

    <!-- BG Side -->
    <div class="bg-side bg-right">
        <img src="/assets/img/items/plant.png" alt="">
    </div>

    <!-- Post / Single -->
    <article class="post single">
        <nav class="post-nav btn-group">
            <a href="#" class="btn btn-secondary btn-sm"><i class="ti-angle-left"></i></a>
            <a href="#" class="btn btn-secondary btn-sm"><i class="ti-layout-grid2"></i></a>
            <a href="#" class="btn btn-secondary btn-sm"><i class="ti-angle-right"></i></a>
        </nav>
        <span class="date text-muted">
            12/12/2012
        </span>
        <h1 class="post-title">
            Road to success
        </h1>
        <ul class="post-meta">
            <li>
                <i class="li-usb1"></i><a href="#">Sport</a>, <a href="#">Motivation</a>
            </li>
            <li><i class="li-feedback"></i>- feedback</li>
        </ul>
        <div class="post-image">
            <img src="/assets/img/posts/post01.jpg" alt="">
        </div>
        <div class="post-content">
        </div>

    </article>
</div>
```
## Notes
* Always prefix assets with `/` to ensure it is referenced correctly
* Always prefix links with `/`

# 3) Place assets in `wwwroot` folder
That's it

# 4) Add CMS Feature
The website is ready to go at this state but it will lacks Content Management Features. Follow instructions in (Adding CMS Feature to Template)[https://github.com/nantcom/webengine/wiki/Adding-CMS-feature-to-Template] to make the website "Editable"