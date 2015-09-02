Assume we are building a website to list bikes.
The main page would have the following layout:

![](http://www.codescms.com/imgs/co_layout1.png)

And the detailed bike page would be like this:

![](http://www.codescms.com/imgs/co_layout2.png)

Looking at those 2 pages as a developer I want to have a Bike class and I want to be able to add bikes using this class and get them from the database using it. I would also want a way to access all of it's properties as simple properties of the instance.

Making the database table bikes, writing a class, writing the CMS to manage these bike objects, adding gallery, categories and properties is a lot of work.
Well, not anymore.
## Adding module
We have a module called Complex Object which is designed to do exactly that.
In the Master Area for testwebsite.com lets add 2 pages, one would be called bikes.php other one would be called
bike.php. Those pages would be connected to the appropriate views shown above.
For the bikes.php page click plus sign next to the Modules and pick Complex Object.

![](http://codescms.com/imgs/co_ma_empty.png)

Complex Object is actually just an Object, but I didn't want to make module name confusing with the programming term.

_**Title**_ would be used as a class name and the title of the admin menu.

_**Database table**_ is obvious.

Now lets start adding properties for our Bike object.

I have identified the following: brand, model, frame material, suspension, description, category and gallery of images.

Each property is added via one line form

![](http://codescms.com/imgs/co_property.png)

_**Field title**_ is the title of the property that would be used in CMS. Once you enter it the normalized version auto-fills the DB field name, it is also the same name that your Bike object would have accessible via $b->property_name

_**Input type**_ is the form input type that would be used in the CMS to manage this property. Possible values are text, date, radio for radiobox, select for selectbox, textarea and the HTML editor (CKEditor).

_**DB field name**_ is the name of the database field that would hold the value of this property.

_**DB type**_ is standard MySQL database types, however codes gives you control to optimize it if you need to.

_**DB length**_ is database field length.

_**DB default**_ is database field default value.

Then goes 4 flags

* _**Required**_ identifies whether CMS would allow you to add an object without this property filled out.

* _**Searchable**_ shows if this property should be searchable within CMS. CMS lists objects of same type (e.g. Bikes) in a paginated table that have a search functionality.

* _**Admin display**_ this flag makes the property appear as a column in the CMS's paginated table of this objects. So essential properties like brand and model in our case would be marked for that. While description is not needed to be in a table view.

* _**Multi-language**_ simplifies properties access if you don't need multi-language. E.g. you want to keep brand name in english across multiple languages. Multi-language doesn't come standard, there is a [separate module](https://github.com/ClearWebSolutions/codes/wiki/Multi-language-module) for that. However the system is designed to support that module whether you use it or not.

In the example above you can see that we selected the radio and system lets you fill out the options for radioboxes including value and label fields. This would only be present for input types like radio and select. Others won't have those options.

_**Add One More Field**_ button allows you to add another property of the object. There is no limit to that.

There are 2 more sections:

_**Gallery**_ where you can add a gallery associated with this object. Read more about Gallery module settings [here](https://github.com/ClearWebSolutions/codes/wiki/Gallery-module), they are the same for this section. But there is also an ability to create multiple galleries per one object.

_**Categories**_ you can assign one or more category types to this object. We created the Categories in [this tutorial](https://github.com/ClearWebSolutions/codes/wiki/Categories-module), as soon as you added categories module they become available under this section.

_**Don't forget to select Yes to include those sections otherwise they would be ignored.**_

After filling out everything for the Bikes object I got the following form:

![](http://codescms.com/imgs/co_master_area.png)

After clicking Add the module gets added.

## CMS area
In the CMS we see the new section Bikes.

![](http://codescms.com/imgs/co_cms_add.png)

It has all the properties we've described above.
Input fields are structured in a way we defined them and we can easily add a few bikes.

![](http://codescms.com/imgs/co_cms_add1.png)

The multiple galleries were selected, this allows to create independent galleries for each bike object. E.g. we can list the full bikes gallery and the features gallery and make them separate.

![](http://codescms.com/imgs/co_cms_list1.png)

Once you added them you can arrange those bikes order and do the search based on the data you entered in the module setup.

## Bubble
Going to `http://localhost/testwebsite.com/bikes.php` shows the bubble with bikes in it as well as categories, which were not seen before, during the categories module adding. Clicking a category sorts the results of this page by category.

![](http://codescms.com/imgs/co_bubble_list.png)

Clicking on a particular bike goes to the `http://localhost/testwebsite.com/bikes.php?bikes_id=XX` and displays the details about the particular bike.

![](http://codescms.com/imgs/co_bubble_details.png)

## Page code
`testwebsite.com/bikes.php` page code is quite simple.
```
<?php
include("header.php");

$smarty->assign("page","bikes");

if($_REQUEST['bikes_id']){
	$bikes = new Bikes($_REQUEST['bikes_id']);
	$smarty->assign_by_ref("bikes", $bikes);
	$smarty->assign_by_ref("request",$_REQUEST);
}else{
	$bikes = new Bikes();
	$smarty->assign_by_ref("bikes_all", $bikes->getAll($_REQUEST));
	$smarty->assign_by_ref("bikes_pagination", $bikes->pagination);
}
$categories = new Category("categories");
$smarty->assign_by_ref("categories", $categories->getAll());

$smarty->display("bikes.tpl");
?>
```
If bike_id is passed we would instantiate a new $bikes instance.
Else we'll just display all the bikes. Pagination is already built in.
What you can already see is that the categories selection is hidden from the view, because once you click a category it gets passed in the $_REQUEST and $bikes->getAll(); knows how to handle it.

However I want bikes.php to go to bike.php?bike_id=XX for particular bike details. 
Lets move that code from bikes.php to bike.php
```
<?php
include("header.php");

$smarty->assign("page","bike");

$bikes = new Bikes($_REQUEST['bikes_id']);
$smarty->assign_by_ref("bikes", $bikes);
$smarty->assign_by_ref("request",$_REQUEST);

$smarty->display("bike.tpl");
?>
```

## Bubble code
As we adjusted the page code, lets copy the bubble code right to the page's template and remove the bubbles.
If we go to `~/testwebsite.com/templates/header.tpl` we'll see the bike module bubble was added to the template.
```
{if $page=='bikes'}{include file='codes/co_bikes.tpl'}{/if}
```
Going to the bubble code `~/testwebsite.com/templates/codes/co_bikes.tpl` we can see the categories code include:
```
{include file='codes/categories.tpl' category_name="categories" category_title="Categories" categories=$categories}
```
Lets move the categories to our template since we don't have subcategories we'll just move this:
```
{section name=i loop=$categories|@count}
     <a href="?categories={$categories[i].id}">{$categories[i].title}</a>
{/section}
```
Moving the `co_bikes.tpl` listing code to the template makes our page fully dynamic.
```
{section name=i loop=$bikes_all}
   <div class="bike">
      <a href="bike.php?bikes_id={$bikes_all[i].id}"><img src="{$bikes_all[i].gallery->imgs.0.url.thumb}" border="0"/></a>
      <div class="desc">{$bikes_all[i].brand} {$bikes_all[i].model}</div>
</div>
{/section}
```

![](http://www.codescms.com/imgs/co_bikes_list.png)

In the same manner moving the code to bike.tpl for displaying the detailed bike description.
`testwebsite.com/templates/codes/co_bikes_details.tpl` has the code to display details of the particularly selected bike. Lets move this code to bike.tpl placing each items in the appropriate place of HTML template.

```
<div class="bike_title">
	{$bikes->brand} {$bikes->model}
</div>

<img src="{$bikes->galleries[0]->imgs[0].url.wide}" border="0" width="1000" class="mainimg"/>

<div class="thumbs">
	<div>
	{section name=i loop=$bikes->galleries[0]->imgs|@count}
		<a href="{$bikes->galleries[0]->imgs[i].url.wide}" rel="gallery" class="fancybox" title="{$bikes->galleries[0]->imgs[i].title}"><img src="{$bikes->galleries[0]->imgs[i].url.thumb}" border="0" width="100"/></a>
	{/section}
	</div>
	<div class="clear"></div>
</div>

<div class="description">
	{$bikes->description}
</div>

<div class="specs">
	<div class="spec">
		<div class="label">Category</div>
		<div class="value">{$bikes->categories->title}</div>
	</div>
	<div class="spec">
		<div class="label">Brand</div>
		<div class="value">{$bikes->brand}</div>
	</div>
	<div class="spec">
		<div class="label">Model</div>
		<div class="value">{$bikes->model}</div>
	</div>
	<div class="spec">
		<div class="label">Frame</div>
		<div class="value">{if $bikes->frame == 0}Carbon{else}Other{/if}</div>
	</div>
	<div class="spec">
		<div class="label">Rear suspension</div>
		<div class="value">{$bikes->rear_suspension}</div>
	</div>
</div>
```
makes that page work.

![](co_bike_details)


I wrote codes a while ago and it still amazes me how much I could achieve in 5 minutes to create a dynamically managed website with custom objects that have a defined structure. I don't have to explain someone how to add those objects - CMS UI is so intuitive and there is nothing but the structured data there.
Well, I have few more things to show though, lets see how to start selling those bikes by adding a [store module](https://github.com/ClearWebSolutions/codes/wiki/Store-module) we've been adding and yes it should take us few minutes as well.