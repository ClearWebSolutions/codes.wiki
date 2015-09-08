In your Master Area select the page you want to add the module to we would be adding to `index.php` in the example below.

In the 'Modules' column click the '+' sign, you'll see a dropdown with a list of available modules.

![codes codesCMS Master Area add module dialog] (http://www.codescms.com/imgs/add_module.png)

All modules description and overview is available [here](https://github.com/ClearWebSolutions/codes/wiki/Modules-Overview)

Let's add some simple module like Gallery, to manage a gallery of images on this page.

Few questions it asks is how to call the menu item in website's CMS, so we'll enter `Home gallery`

Next is the folder to upload the images to, I choose `assets/imgs/home`

Last question is how many copies of same image to create. Basically you upload HD pictures and it will resize and crop by creating the appropriate copies of the original with the specified suffixes.
By default your image is stored with _original prefix, _full gets created for 1200x800 copy by default, and one more gets created with _admin prefix resized to become a thumbnail in the CMS system.

So I choose to create one more cause I want to create a wide copies of each image with _wide suffix added to it.

![codes codesCMS Master Area add Gallery module dialog](http://www.codescms.com/imgs/add_gallery.png)

After that just click 'Add Module' and you'll see the gallery module was added to that page.

![codes Module added](http://www.codescms.com/imgs/module_added.png)

You can even select it and edit it.

So as we added the module let's see what it did and how it works.

### CMS part
First of all let's go to our website's CMS and see what's going on there:
`http://localhost/testwebsite.com/admin`
```
u: admin
p: qwerty
```

You can see that the 'Home gallery' menu was added. Inside you have a way to add images, order them by drag and drop, add alt text to each image, delete them. Pretty much that's all you need to manage a gallery.

![code gallery module CMS] (http://www.codescms.com/imgs/gallery_cms.png)

### Page
Now let's go to the actual `index.php` page and see how the gallery was added there.

![codes gallery bubble] (http://www.codescms.com/imgs/bubble_gallery.png)

You can see that it didn't interfere with your page's design and it just added a semi-transparent bubble with the images we just uploaded. The bubble is an important concept that allows to inject CMS parts to the template code and not interfere with your design.

### Bubble code 
To put those images to your page just open the `testwebsite.com/templates/codes/home_gallery.tpl` and copy paste the part related to displaying images right into your template.
Below is the code responsible for listing your gallery images. You can see that even the variable name is same as the gallery name you entered in the Master Area.
```
{section name=i loop=$home_gallery->imgs|@count}
   <a href="{$home_gallery->imgs[i].url.full}" rel="gallery" class="fancybox" title="{$home_gallery->imgs[i].title}"><img src="{$home_gallery->imgs[i].url.admin}" border="0"/></a>
{/section}
```
You can see that the image urls are available through the `$home_gallery` object with prefixes:
`$home_gallery->imgs[i].url.full` of course if you'll use `$home_gallery->imgs[i].url.wide` you'll see the wide version we created in Master Area.

Once you have put the code into your own template you can remove the gallery bubble by commenting it out in `header.tpl`:

```
<div class="codes">
	<!--{if $page=='index'}{include file='codes/home_gallery.tpl'}{/if}-->
</div>
```

### Page code
If you open your `index.php` where we were adding this module you'll see 2 lines of code were added to create the `$home_gallery` object and pass it to the smarty template.

```
<?php
include("header.php");

$smarty->assign("page","index");

$home_gallery = new Gallery(1);
$smarty->assign_by_ref("home_gallery", $home_gallery);

$smarty->display("index.tpl");
?>
```

This is it, you are done. 

Main purpose of this system was to tremendously speed up the common tasks you are dealing while developing websites with managed content. Spend more time developing things that are unique and don't waste any more time developing things that are repeating. 

Use codes, hope you enjoy it!
