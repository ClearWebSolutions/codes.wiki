In your Master Area select the page you want to add the module to (index.php in the example below)

In the 'Modules' column click the '+' sign, you'll see a dropdown with a list of available modules.

![alt tag] (http://www.codescms.com/imgs/add_module.png)

All modules description and overview is available [here]() TODO: Add link...

Lets add some simple module like a Gallery, to manage a gallery of images on this page.

Few questions it asks is how to call the menu item in website's CMS, so I enter 'Home gallery'

Next is the folder to upload the images to, I choose assets/imgs/home

Last question is how many copies of same image to create. Basically you upload HD pictures and it will resize and crop by creating the appropriate copies of the original with the specified suffixes.
By default your image is stored with _original prefix, _full gets created for 1200x800 copy by default, and one more gets created with _admin prefix resized to become a thumbnail in the CMS system.

So I choose to create one more cause I want to create a wide copies of each image with _wide suffix added to it.

![alt tag](http://www.codescms.com/imgs/add_gallery.png)

After that just click 'Add Module' and you'll see the gallery module was added to that page.

![alt tag](http://www.codescms.com/imgs/module_added.png)

You can even select it and edit it.

So as we added the module lets see what it did and how it works.

First of all lets go to our website's CMS and see what's going on there:
`http://localhost/testwebsite.com/admin`
```
u: admin
p: qwerty
```

You can see that the 'Home gallery' menu was added. Inside you have a way to add images, order them by drag and drop, add alt text to each image, delete them. Pretty much that's all you need to manage a gallery.

![alt tag] (http://www.codescms.com/imgs/gallery_cms.png)

Now lets go to the actual index.php page and see how the gallery was added there.

![alt tag] (http://www.codescms.com/imgs/bubble_gallery.png)

You can see that it didn't interfere with your page's design and it just added a semi-transparent bubble with the images we just uploaded. The bubble is an important concept that allows to inject CMS parts to the template code and not interfere with your design.

To put those images to your page just open the templates/codes/home_gallery.tpl and copy paste the part related to displaying images right into your template.


Remove the gallery bubble by commenting it out in header.tpl

This is it, you are done. Spend more time developing things that are unique and don't waste any more time developing CMS use codes, hope you'll enjoy it!


