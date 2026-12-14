# Core 1.0.10

Core functionality of your website. Extension for Yellow. Developed by Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to install an extension

[Download ZIP file](https://github.com/annaesvensson/yellow-core/archive/refs/heads/main.zip) and copy it into your `system/extensions` folder. [Learn more about extensions](https://github.com/annaesvensson/yellow-update).

## How to edit a website in a text editor

You can edit your website in a text editor. The `content` folder contains the content files of the website. You can edit your website here. The `media` folder contains the media files of the website. You can store your images and files here. The `system` folder contains the system files of the website. You can find configuration files here.

At the top of a page you can change `Title` and other [page settings](#settings-page). Below you can change text and images. If you want that a different page title is shown in the navigation, use `TitleNavigation` with a short title for the navigation. Text formatting with Markdown is supported. [Learn more about text formatting](https://github.com/annaesvensson/yellow-markdown).

## How to customise a website

The first option is to customise your website using [extensions](https://github.com/annaesvensson/yellow-update). There are extensions with additional features, languages and themes that you can install. The idea is that a new installation includes the most important things for a small website. You can install more extensions later and also make your own extensions. This allows you to customise nearly every aspect of a website.

The second option is to customise your website using [settings](#settings), for example the name of your website. The system settings contain the settings of your website and of all installed extensions. A new installation will automatically set `Sitename`, `Author`, `Email`, `From` and `Language`. All system settings are stored in file `system/extensions/yellow-system.ini`.

The third option is to customise your website using [HTML and CSS](#how-to-customise-html-and-css). All HTML files are stored in your `system/layouts` folder. All CSS files are stored in your `system/themes` folder. You can change these files as you like and also add your own files. Your changes will not be overwritten when the website is updated.

## How to customise HTML and CSS

You can customise the appearance of your website with HTML and CSS. All HTML files are stored in your `system/layouts` folder. All CSS files are stored in your `system/themes` folder. You can change these files as you like and also add your own files. Your changes will not be overwritten when the website is updated.

The default theme is defined in the [system settings](#settings-system) in file `system/extensions/yellow-system.ini`. A different theme can be defined in the [page settings](#settings-page) at the top of each page, for example `Theme: stockholm`.

A website may have HTML, CSS, JavaScript and other files, which are commonly referred to as assets. You can change these files as you like or delete them if you don't need them. Direct access to the `system` folder is not allowed. That's why assets are available via the virtual location `/assets/`. The file formats CSS, GIF, ICO, JS, JPEG, JPG, JSON, MAP, PNG, SCSS, SVG, WEBMANIFEST, WOFF and WOFF2 are supported. For example the CSS file for the Stockholm theme would be file `system/themes/stockholm.css`, available on your website as `http://website/assets/stockholm.css`.

A website usually has a small icon, sometimes called a favicon, which is automatically included in your website. Your web browser displays this icon in bookmarks and the address bar. For example the icon for the Stockholm theme would be file `system/themes/stockholm.png`, available on your website as `http://website/assets/stockholm.png`.

## How to customise languages

You can customise the language of your website with language settings. All language settings are stored in file `system/extensions/yellow-language.ini`. You can change this file as you like and also add your own language settings, for example image captions. Your changes will not be overwritten when the website is updated.

The default language is defined in the [system settings](#settings-system) in file `system/extensions/yellow-system.ini`. A different language can be defined in the [page settings](#settings-page) at the top of each page, for example `Language: en`.

A website may have more than one language and you might want to use the multi language mode. Open file `system/extensions/yellow-system.ini` and change `CoreMultiLanguageMode: 1`. Then create a new content folder for each language and move the existing content folders inside. For example `content/1-en/1-home`, `content/2-de/1-home` and `content/3-sv/1-home`. You can also create an additional content folder `content/default/`, without anything inside, then you get a home page that automatically detects the visitor's language.

## How to customise an error page

An error page will be displayed for missing files and other errors. You can customise the error page for missing files by editing file `content/shared/page-error-404.md`. For a static website you may need to configure your web server to display the generated `404.html` file.

## How to customise a page footer

A page footer can be displayed at the bottom of every page. You can customise the page footer by editing file `content/shared/footer.md`. You can also edit the HTML files in your `system/layouts` folder, if you want to customise the default HTML footer.

## How to redirect a page

Set `Redirect` in the [page settings](#settings-page) at the top of a page. For example `Redirect: /wiki/wiki-example-page` or `Redirect: https://mayberg.se/yellow-content-management-system`. The page will be redirected to another page or URL. You can continue to edit the page in the [web browser](https://github.com/annaesvensson/yellow-edit) and text editor.

## How to hide a page

Set `Status: unlisted` in the [page settings](#settings-page) at the top of a page. The page is no longer visible in navigation, sitemap and search results. You can choose between different [status values](#settings-status), to control who can see and access a page.

## How to delete a page

You can manually delete content files from the `content` folder or use the [web browser](https://github.com/annaesvensson/yellow-edit).

## How to use the command line

For developers and designers there are various development tools available at the command line. This allows you, for example, to [start a web server](https://github.com/annaesvensson/yellow-serve) and [generate a static website](https://github.com/annaesvensson/yellow-generate). The available commands depend on extensions installed. Open a terminal window. Go to your installation folder, where the file `yellow.php` is. Type `php yellow.php` to show available commands.

The following commands are available:

`php yellow.php about` = Show extensions, [requires update extension](https://github.com/annaesvensson/yellow-update)  
`php yellow.php check` = Find broken links, [requires check extension](https://github.com/annaesvensson/yellow-check)  
`php yellow.php clean` = Clean static website, [requires generate extension](https://github.com/annaesvensson/yellow-generate)  
`php yellow.php generate` = Generate static website, [requires generate extension](https://github.com/annaesvensson/yellow-generate)  
`php yellow.php install` = Install extensions, [requires update extension](https://github.com/annaesvensson/yellow-update)  
`php yellow.php maintain` = Maintain extensions, [requires maintain extension](https://github.com/annaesvensson/yellow-maintain)  
`php yellow.php serve` = Start web server, [requires serve extension](https://github.com/annaesvensson/yellow-serve)  
`php yellow.php skip installation` = Skip installation, [requires install extension](https://github.com/annaesvensson/yellow-install)  
`php yellow.php traffic` = Create traffic analytics, [requires traffic extension](https://github.com/annaesvensson/yellow-traffic)  
`php yellow.php uninstall` = Uninstall extensions, [requires update extension](https://github.com/annaesvensson/yellow-update)  
`php yellow.php update` = Update extensions, [requires update extension](https://github.com/annaesvensson/yellow-update)  
`php yellow.php user` = Create user accounts, [requires edit extension](https://github.com/annaesvensson/yellow-edit)  

## How to use the file system

You can store content files in your `content` folder. Prefix and suffix are removed from the URL, so that it looks better. For example the folder `content/1-home` is available on your website as `http://website/`. The folder `content/2-wiki` is available on your website as `http://website/wiki/`. The file `content/2-wiki/wiki-example.md` is available on your website as `http://website/wiki/wiki-example`. In other words, what you see in the file system is the website you get.

You can store media files in your `media` folder. The `media/downloads` folder contains files for download. The `media/images` contains images. The `media/thumbnails` folder contains image thumbnails. You can also create additional folders and organise files as you like. Essentially, any media file can be downloaded from your website.

While most folders are available on your website, there are three exceptions. The `content/1-home` folder must not contain subfolders. The `content/shared` folder is not available, it may only be included in other folders. The `system` folder is not available, it may only be accessed via the virtual location `/assets/`.

## Examples

Content file with normal page:

    ---
    Title: Normal page
    ---
    This is an example page.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.

Content file with short title for the navigation:

    ---
    Title: Example page
    TitleNavigation: Example
    ---
    This is an example page with a short title for the navigation.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.


Content file with redirection:

    ---
    Title: Redirect page
    Redirect: /wiki/wiki-example-page
    ---
    This page will be redirected to another page.

Content file with unlisted page:

    ---
    Title: Unlisted page
    Status: unlisted
    ---
    This page is not visible in navigation, sitemap and search results.

Content file for error page:

    ---
    Title: File not found
    Layout: error
    ---
    The requested file was not found. Oh no…

Content file for page footer:

    ---
    Title: Footer
    ---
    Copyright © Website 

Layout file for default page:

    <?php $this->yellow->layout("header") ?>
    <div class="content">
    <div class="main" role="main">
    <h1><?php echo $this->yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $this->yellow->page->getContentHtml() ?>
    </div>
    </div>
    <?php $this->yellow->layout("footer") ?>

## Settings

<a id="settings-system"></a>The following settings can be configured in file `system/extensions/yellow-system.ini`:

`Sitename` = name of the website  
`Author` = name of the webmaster  
`Email` = email of the webmaster  
`From` = email for outgoing messages  
`Language` = default language, e.g. `en`  
`Layout` = default layout  
`Theme` = default theme  
`Parser` = default content parser  
`Status` = default page status, [supported status values](#settings-status)  
`CoreServerUrl` = URL of the website, `auto` for automatic detection  
`CoreTimezone` = timezone of the website, [supported timezones](https://www.php.net/manual/en/timezones.php)  
`CoreContentExtension` = file extension for content  
`CoreContentDefaultFile` = content file for folders  
`CoreContentErrorFile` = content file for error page  
`CoreLanguageFile` = file with language settings  
`CoreUserFile` = file with user settings  
`CoreWebsiteFile` = log file of the website, `none` to disable  
`CoreAssetLocation` = location for virtually mapped system files  
`CoreMediaLocation` = location for media files  
`CoreDownloadLocation` = location for downloads  
`CoreImageLocation` = location for images  
`CoreThumbnailLocation` = location for thumbnails  
`CoreMultiLanguageMode` = enable multi language mode, 1 or 0  
`CoreDebugMode` = enable debug mode, 0 to 3  

<a id="settings-page"></a>The following settings can be configured at the top of a page:

`Title` = page title  
`TitleContent` = page title shown in content  
`TitleNavigation` = page title shown in navigation  
`TitleHeader` = page title shown in web browser  
`TitleSlug` = page title used for saving the page  
`Description` = page description  
`Author` = page author(s), comma separated  
`Email` = email of page author  
`Language` = page language, e.g. `en`  
`Layout` = page layout  
`LayoutNew` = page layout for creating a new page  
`Theme` = page theme  
`Parser` = page content parser  
`Status` = page status, [supported status values](#settings-status)  
`Redirect` = redirect to another page or URL  
`Image` = page image  
`ImageAlt` = description of the page image  
`Modified` = page modification date, YYYY-MM-DD format  
`Published` = page publication date, YYYY-MM-DD format  
`Tag` = page tag(s) for categorisation, comma separated  
`Generate` = option(s) for generating a static website, comma separated  
`Comment` = option(s) for showing comments, comma separated  

<a id="settings-status"></a>The following page status values are supported:

`public` = page is a normal page  
`draft` = page is not visible, user needs to log in, [requires draft extension](https://github.com/annaesvensson/yellow-draft)  
`unlisted` = page is not visible, but can be accessed with the correct link  
`shared` = page is not visible, but can be included in other pages  

<a id="settings-files"></a>The following files can be customised:

`content/1-home/page.md` = content file for home page  
`content/shared/page-error-404.md` = content file for error page  
`content/shared/footer.md` = content file for page footer  
`system/layouts/default.html` = layout file for default page  
`system/layouts/error.html` = layout file for error page  
`system/layouts/header.html` = layout file for default HTML header  
`system/layouts/footer.html` = layout file for default HTML footer  
`system/layouts/navigation.html` = layout file for default HTML navigation  
`system/layouts/pagination.html` = layout file for default HTML pagination  

The following files are important for the functionality of the website:

`system/extensions/yellow-system.ini` = file with system settings  
`system/extensions/yellow-language.ini` = file with language settings  
`system/extensions/yellow-user.ini` = file with user settings  
`system/extensions/yellow-website.log` = log file of the website  

The following files are part of the update mechanism:

`system/extensions/yellow-update-installed.ini` = file with update settings for installed extensions  
`system/extensions/yellow-update-maintained.ini` = file with update settings for maintained extensions  

## Acknowledgements

This extension includes contributions by David Fehrmann and Mark Seuffert. Thank you for the good work.
