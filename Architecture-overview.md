![tag alt](http://codescms.com/imgs/architecture.png)

CodesCMS is not just CMS. That's why it's called codes most of the times.
It does multiple things. Let's look at the image above.
Left side is your Master Area. It's where the webmaster develops a website, adds pages and modules.
The right side represents the result of the left side work - the website itself with CMS.

So the development of website usually goes like this:
* create UI design in Photoshop
* create HTML/CSS/JavaScript templates
* create database to manage data
* create classes to manage this data
* create dynamic scripts to manage and display this data
* convert templates to dynamic scripts that allow to display this data

I assume you have first 2 covered, the rest gets taken care of by codes.
Once you create a page in codes and assign a template to it you are able to add modules to that page.
From simple modules like Content, to much more complex like Complex Object.
So once you created a page and added a module, the system does 4 things:
* creates database to store data, depending on the module and structure
* creates/adds the appropriate base classes to manage this data that you can inherit from for any custom functionality. (actually inherited empty class gets created for you by the module as well)
* creates CMS page to manage this data with nice interface easy to use and understand by anyone
* creates a bubble on the page with the code that displays dynamic data
A bubble concept is just a template included on the page once the module is added. It doesn't interfere with your
design and you don't need to adjust any of your HTML/CSS code to fit in. It's the other way around, you just copy the data and fit it in your template, then delete or comment the bubble include line from template.

Main thing here is that the Master Area knows about the Website, but the Website doesn't need the Master Area to function. Master Area is a tool to develop Website with CMS in a very short time using technics like scaffolding, dynamic code injection and dynamic code generation. Pretty much Master Area writes the code for you and then you owe this code and do whatever you want with it.

How to use the system and detailed modules description is explained in detail in [this wiki](https://github.com/ClearWebSolutions/codes/wiki)