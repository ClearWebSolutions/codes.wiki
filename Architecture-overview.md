![tag alt](http://codescms.com/imgs/architecture.png)

CodesCMS is not just CMS. That's why I call it codes most of the times.
It does multiple things. Lets look at the image above.
Left side is your "rails" environment, I call it Master Area. It's where the webmaster develops a website, adds pages and modules.
The right side represents the result of the left side work - the website itself with CMS supporting it's data.

So the development of website usually goes like this:
* create UI design in Photoshop
* create HTML/CSS/JavaScript templates
* create database to manage data
* create classes to manage this data
* create dynamic scripts to manage and display this data
* convert templates to dynamic scripts that allow to display this data

I assume you have first 2 covered, the rest gets taken care of by codes.
Once you create a page in codes and assign a template to it you are able to add modules to that page.
From simple modules like Content, to much more complex like Complex Objects management.
So once you created a page and added a module, during the module adding process the system does 4 things:
* creates database to store data, depending on the module and structure
* creates/adds the appropriate base classes to manage this data that you can inherit from for any custom functionality
* creates CMS page to manage this data with nice interface easy to use and understand by anyone
* creates a bubble on the page with the code that displays dynamic data
A bubble concept is just a template included on the page during adding the module. It doesn't interfere with your
design and you don't need to adjust any of your HTML/CSS code to fit in. It's the other way around, you just copy the data and fit it in your template, then delete the include line from template.

Main thing here is that the left part knows about the right one, but the right one doesn't need the left one to function. Left part (Master Area) is a tool to develop right part (the website and CMS) in a very short time using technics like scaffolding, dynamic code injection and dynamic code generation.

How to use the system and detailed modules description is explained in detail in [this wiki](https://github.com/ClearWebSolutions/codes/wiki)