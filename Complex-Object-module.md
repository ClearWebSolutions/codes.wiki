Assume we are building a website to list bikes.
The main page would have the following layout:
![](http://www.codescms.com/imgs/co_layout1.png)
And the detailed bike page would be like this:
![](http://www.codescms.com/imgs/co_layout2.png)

Looking at those 2 pages I want to have a Bike class and I want to be able to add bikes using this class and get them from the database using it. I would also want a way to access all of it's properties as simple properties of the instance.
Of course making the database table bikes, writing a class, writing the CMS to manage these bike objects, adding gallery, categories and properties is a lot of work.
Well, not anymore.
## Adding module
We have a module called Complex Object which is designed to do exactly that.
In the Master Area for testwebsite.com lets add 2 pages, one would be called bikes.php other would be called
bike.php. Those pages would be connected to the appropriate views shown above.
For the bikes.php page click plus sign next to the Modules and pick Complex Object.
![]()
Complex Object is actually just an Object, but I wanted to emphasize the complexity of this module in the name.
Classname 
Adding properties to your object is simple.
Type the property name, it would automatically adjust it to name the database column, it will also create same property in the Bike class.
Pick the property type, also you can pick a custom input type. Input type is used for the CMS.
Few flags searchable, display on admin etc.
We want to track our bikes Brands, Models, Suspension and Frame material.
We also want to categorize each bike to some proper category of riding style: Downhill, Freeride etc.
For categories we would add a categories and just pick the one we have [created before](https://github.com/ClearWebSolutions/codes/wiki/Categories-module).
Lastly we want each Bike object to have a gallery of images associated with it, so we fill out the Gallery section in a same way we did it in the [Gallery module](https://github.com/ClearWebSolutions/codes/wiki/Gallery-module)
After clicking Add the module gets added.
## CMS area
In the CMS we see the new section Bikes.
![]()
It does have all the items we've described above the gallery, properties and categories. Input fields are structured in a way we defined them and we can easily add a few bikes.
![]()
As you can see one of the features is to arrange those bikes order and do the search based on the data you entered in the module setup. If you need something extra you can always modify the admin area scripts and views manually to make sure you have all the functionality you need.
## Bubble
Going to `http://localhost/testwebsite.com/bikes.php` shows the bubble with bikes in it as well as categories, which were not seen before during the categories module adding. Clicking a categorie sorts the results of this page by category. 
![](bikes)
Clicking on a particular bike goes to the `http://localhost/testwebsite.com/bikes.php?id=XX` and displays the details about the particular bike.
![](bike details)
## Page code
Looking at the page code we see how everything works and how well structured our code is. All the Bike instances have the properties we assigned to them in the Complex Object module setup.
However I want bikes.php to go to bike.php?id=XX for particular bike details. 
Lets move that code from bikes.php to bike.php
```
code here
```
## Bubble code
As we adjusted the page code, lets copy the bubble code right to the page and remove the bubbles.
If we go to `~/testwebsite.com/templates/header.tpl` we'll see the bike module bubble was added to the template.
```
bubble code
```
Going to the bubble code `~/testwebsite.com/templates/codes/bike_module.tpl` and taking out the code to display categories:
```
categories code
```
and bikes themselves:
```
bikes code
```
Moving them to our bikes.tpl makes our page work.
![]()
Now lets move the bubble to the bike.php and it's according bike.tpl for detailed view.
```
bike details code here
```
We have already took care of the bike.php PHP code and since now the bike details template code is in place.
The details page starts to work as well:
![]()

I wrote codes a while ago and it still amazes me how much I could achieve in 5 minutes to create a dynamically managed website with custom objects that have a defined structure. I don't have to explain someone how to add those objects - CMS UI is so intuitive and there is nothing but the structured data there.
Well, I have few more things to show though, lets see how to start selling those bikes by adding a [store module](https://github.com/ClearWebSolutions/codes/wiki/Store-module) we've been adding and yes it should take us few minutes as well.