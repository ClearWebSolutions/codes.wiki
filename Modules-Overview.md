Module is a piece of the functionality that often repeats on different pages or websites.
Module in codes applies to the page. Modules like Gallery could be applied to different pages.
Module like Store or Multi-language applies only once.

So far codes have these modules:

* [Categories] (https://github.com/ClearWebSolutions/codes/wiki/Categories-module)
* [Complex Object] (https://github.com/ClearWebSolutions/codes/wiki/Complex-Object-module)
* [Content] (https://github.com/ClearWebSolutions/codes/wiki/Content-module)
* [Gallery] (https://github.com/ClearWebSolutions/codes/wiki/Gallery-module)
* [Multi-Language] (https://github.com/ClearWebSolutions/codes/wiki/Multi-language-module)
* [Store] (https://github.com/ClearWebSolutions/codes/wiki/Store-module)

Since the system is open source, you can easily create new modules yourself. 
E.g. Forms is a good candidate for a module, lots of websites have forms and collect data.
User management is another good example.

Let's see what does module do.

1. manipulates with database of the website to make sure it can store the data

2. copies or generates PHP classes based on settings

3. manipulates the `templates/header.tpl` template by inserting the bubble (read about bubble on [this page](https://github.com/ClearWebSolutions/codes/wiki/Adding-modules))

4. adds code to the PHP page you are applying it to

5. modifies website CMS by including the new menu elements and pages to manage new functionality that module provides

Going through each module will give an in depth look at what it does.