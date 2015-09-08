I assume you have HTML/CSS/JavaScript pages already designed and coded.
Let's convert them to [smarty](http://www.smarty.net/) templates. It's quite quick.
Goto your newly created project's template folder `~/htdocs/testwebsite.com/templates/`
You'll see 
```
header.tpl
index.tpl
footer.tpl
```
Simply breakdown your html files into these 3 or more parts (header, main and footer) and paste parts to the appropriate templates. `header.tpl` and `footer.tpl` are the required ones, others are up to you. Please don't remove the `header.tpl` code and includes they are required for proper functioning of the system. However you can add your own includes and code there as you wish.
On top of that you can create new templates with same footer and header.
Example: you can call one as `product_details.tpl` for the page that lists details of your product, or something broader like `layout1.tpl` for particular page layout etc.

Whole purpose of doing that is to make footer and header reusable and make sure that the header is holding the code that needs to be there for the proper functioning of the default codesCMS functionality.

Below is an example of the `index.tpl`
```
{include file='header.tpl'}

your page's main HTML goes here

{include file='footer.tpl'}
```
Once you've created a few templates, you are ready to [add pages](https://github.com/ClearWebSolutions/codes/wiki/Adding-page-to-the-website) that would be using them.