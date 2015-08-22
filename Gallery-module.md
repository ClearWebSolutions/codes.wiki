Gallery module is a module to manage a gallery of images.

I have created a `gallery.php` page for this module, lets assume it has a layout that looks like the one shown below. Layout/design could be anything codes doesn't interfere with your design.

![](http://www.codescms.com/imgs/gallery_layout1.png)

## Adding module
In Master Area select the added page (e.g. `gallery.php`) and click plus sign next to Modules.
Select Gallery from the dropdown.

![](http://www.codescms.com/imgs/gallery_master.png)

Name the gallery for website CMS's menu item that would be added.

Provide the path to where the uploaded images would be stored.

Pick the amount of copies you'd like to create. 
Once you upload the images, the script would create few copies to match the sizes you want.
Those images would be stored with the appropriate suffixes and would be accessible via gallery module API with these suffixes as well. Crop flag means resize to this size and crop the extra, no crop just resizes proportionally.
E.g. if you are writing instagram you'll select a crop flag since you want images to be square and not wide or tall.

## Bubble
Once you are done go to your page and you'll see a gallery module's bubble was added.

![](http://www.codescms.com/imgs/gallery_bubble.png)

## CMS area
Go to `http://localhost/testwebsite.com/admin` and see how the new Gallery item appeared in the menu.
Going there you'll see a plus sign to upload images and cross to delete selected.
You can also rearrange them by drag and drop.

![](http://www.codescms.com/imgs/gallery_cms1.png)

Uploaded images would appear in the bubble.

![](http://www.codescms.com/imgs/gallery_bubble1.png)

## Bubble code
Go to the bubble template code. 

```
{section name=i loop=$gallery->imgs|@count}
 <a href="{$gallery->imgs[i].url.full}" rel="gallery" class="fancybox" title="{$gallery->imgs[i].title}"><img src="{$gallery->imgs[i].url.admin}" border="0"/></a>
{/section}
```

Copy it to `gallery.tpl` page's template:

```
//your HTML layout here
{section name=i loop=$gallery->imgs|@count}
 <a href="{$gallery->imgs[i].url.hd}" rel="gallery" class="fancybox" title="{$gallery->imgs[i].title}"><img src="{$gallery->imgs[i].url.thumb}" border="0"/></a>
{/section}
//continue your HTML layout here
```
Gallery is integrated to your page's layout

![](http://www.codescms.com/imgs/gallery_integrated.png)

Remember the hd suffix we created to keep the high res size of the images, use it instead of default full.
Use thumb that we also created instead of admin suffix.
'A' tag has fancybox class, since we include jquery fancybox as part of codes you'll be able to click the image and see an hd version in lightbox.

![](http://www.codescms.com/imgs/gallery_lightbox.png)

## Page code
`gallery.php` has a simple Gallery class initialization added by codes and it is passing the gallery object to smarty.

```
<?php
include("header.php");

$smarty->assign("page","gallery");

$gallery = new Gallery(2);
$smarty->assign_by_ref("gallery", $gallery);

$smarty->display("gallery.tpl");
?>
```

## Removing bubble
Commenting out the `header.tpl` gallery bubble template include would remove the bubble.

```
<div class="codes">
	<!--{if $page=='gallery'}{include file='codes/gallery.tpl'}{/if}-->
</div>
```

## Adding other modules to same page
However lets keep it and see how can we add Content module to the same page.
You can read on the Content Module [here](test).
But I just want to show that two different modules could be added to same page, you'll just see two bubbles.
Also of course you better pick the Gallery as part of Content module if those two are related.
And you can do what we just did if you want to keep them logically separate, e.g. you want to use this content on multiple pages or have this gallery on multiple pages. To do that you'll just have to manually init the Gallery with the right gallery id in the page's php file and put the gallery code to page's tpl.

![]()

This shows how flexible you can be and how little time you need to have tons of managed image galleries at your service.