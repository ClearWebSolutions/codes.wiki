Gallery module is a module to manage a gallery of images.

I have created a gallery.php page for this module, lets assume it has a layout that looks like this.
Layout/design could be anything codes doesn't interfere with your design.

![alt tag]()

In Master Area select the added page (e.g. `gallery.php`) and click plus sign next to Modules.
Select Gallery from the dropdown.

![alt tag]()

Name the gallery for website CMS's menu item that would be added.

Provide the path to where the uploaded images would be stored.

Pic the amount of copies you'd like to create. 
Once you upload the images there would be few copies created to match the sizes you want.
Those images would be stored with the appropriate suffixes and would be accessible via gallery module API by this suffixes as well.

Once you are done go to your page and you'll see a bubble was added.

![alt tag]()

Go to `http://localhost/testwebsite.com/admin` and see how the new Gallery item appeared in the menu.
Going there you'll see a plus sign to upload images and cross to delete selected.
You can also rearrange them by drag and drop.

![alt tag]()

Added images would appear in the bubble.

![alt tag]()

Go to the bubble template code. 
```
bubble template code
```
we can copy it to page's template
```
page's template here
```
Copy the loop and display all the images on your page. Remember the hd suffix we created to keep the high res size of the images? Add fancybox class to `a` tag wrapping images and set `href` parameter to the hd suffixed image. Since we have fancybox as part of codes you'll be able to click the image and see an hd version in lightbox.

![alt tag]()

`gallery.php` has a simple Gallery class initialization and passing the gallery object to smarty.

```
gallery.php
```

Commenting out the `header.tpl` gallery bubble template include would remove the bubble.

```
header.tpl code bubble comment
```

However lets keep it and see how can we add Content module to the same page.
You can read on the Content Module [here]().
But I just want to show that two different modules could be added to same page, you'll just see two bubbles.
Also of course you better pick the Gallery as part of Content module if those two are related.
And you can do what we just did if you want to keep them separate, e.g. you want to use this content on multiple pages or have this gallery on multiple pages. To do that you'll just have to manually init the Gallery with the right gallery id in the page's php file and put the gallery code to page's tpl.

![alt tag]()

This shows how flexible you can be and how little time you need to have tons of managed image galleries.