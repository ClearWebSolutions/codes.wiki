## Adding module
## CMS area
## Bubble
## Page code
## Bubble code

Some pages need some content here or there, whether it's an HTML or plain text.
To manage such content we use Content module.

Lets assume you have a simple page layout like this:

![](http://www.codescms.com/imgs/content_layout.png)

You can identify two content areas the main one and the side content.
## Adding module
Go to Master Area for `testwebsite.com` and click on the `index.php` page we have created in the [initial tutorial](https://github.com/ClearWebSolutions/codes/wiki/Adding-page-to-the-website).
Click on the plus sign next to Modules and select Content from the dropdown

![](http://www.codescms.com/imgs/content_module.png)

Page title is used to name the menu item in the website CMS. 

Parent is identifying if you want to make this page as a parent of some page, we will omit it in this tutorial.

This page is template? The page can only be a template if it has a parent. It means if it does, it allows you to create unlimited amount of pages under the parent in the website CMS, giving this power to the website owner.

Amount of editing zones this page has. We have two, the Main text and the Side text. Once you change dropdown to 2 their titles would be asked, those titles are used in website CMS to name the associated editors.

Lastly there is an option to add a gallery right along with Content module, it is handy if, say, you have a rotating banner and couple areas of text. So you don't have to add gallery module separately. Again for simplicity we will omit this option.

If you filled the form and clicked Add Module you should be able to see Content module bubble added to the page of the website you were applying the module to.

![](http://www.codescms.com/imgs/content_bubble.png)

## Bubble code
`testwebsite.com/templates/header.tpl` is where the bubble was added
```
<div class="codes">
   {if $page=='index'}{include file='codes/content.tpl'}{/if}
</div>
```
inside the bubble `content.tpl` you can see how to access all the desired properties like titles of the areas, their content and gallery images if you've chosen to have a gallery.
```
below is the way you insert the content of the first content area to the template:
{$p->content1}
```
## Page code
On the page itself (`testwebsite.com/index.php` in our case) you'll see below code was added initializing the Content module via Page class and passing it to smarty.
```
$p = new Page(1);
$smarty->assign_by_ref("p", $p);
```
## CMS area
Assuming your `index.tpl` had some text just copy it to the CMS of testwebsite

![](http://www.codescms.com/imgs/content_cms.png)

![](http://www.codescms.com/imgs/content_cms1.png)

If you have modified index.tpl code to something like below and assuming the divs were already there.
```
<div class="content main">
	{$p->content1}
</div>
<div class="content side">
	{$p->content2}
</div>
```
You would see a result

![codes codesCMS content added](http://www.codescms.com/imgs/content_added.png)

Congratulation you have a page with dynamically managed content. Of course I removed the bubble include from `header.tpl`