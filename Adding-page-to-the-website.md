Adding pages is simple.

Goto Master Area associated with your website:

![codes codesCMS MasterArea website view](http://codescms.com/imgs/new_website2.png)

In the right column with 'Pages' title click the '+' icon, you'll see a popup

![codes codesCMS Master Area add page dialog](http://codescms.com/imgs/add_page.png)

Fill out the page name and assign the template to it. Only restriction is you can not use the `header.php` for your name. Your templates created in the previous step should be available there, only `header.tpl` and `footer.tpl` ones are ignored.

Click Add and you are done.

In your `../testwebsite.com` you should see the new `index.php` page was created.

This is it's code:
```
<?php
include("header.php");

$smarty->assign("page","index");

$smarty->display("index.tpl");
?>
```
including the header, passing the page name to smarty and rendering the `index.tpl` template.
Very simple, but that's what we want :)

Let's [add some module](https://github.com/ClearWebSolutions/codes/wiki/Adding-modules) to this page.


