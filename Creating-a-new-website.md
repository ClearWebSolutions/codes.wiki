Once you've installed the codes system you want to start using it.
First step is creating a new website.

Launch your webserver and reach out to _http://localhost/codes/_ assuming your codes folder is under your server htdocs or public_html folder.
If you have completed the [installation instructions](https://github.com/ClearWebSolutions/codes) properly you should see the main screen:

![alt tag] (http://codescms.com/imgs/1.png)

In top right corner click 'new website' link and fill in the website name (e.g. testwebsite.com) and database name
(e.g. testwebsite), you can keep the DB_PREFIX empty if you don't have a database already.

![alt tag] (http://codescms.com/imgs/new_website.png)

You should see this once you are done:

![alt tag] (http://codescms.com/imgs/new_website2.png)

What it does is:

1. creates a new folder in your webserver with the name you entered as a website name

2. it will create a new database with the database name you have provided with about 5 tables that are essential for the codesCMS system

3. it will copy the core of the system into that folder and will provide you with the following folder structure:

```
/admin
/assets
/class
/templates
/templates_c
header.php
```
**admin** folder is where all the CMS UI is located 

**assets** is where you store your CSS, javascript and images

**class** folder is where the main PHP functionality lives (db, base classes, classes inherited from base ones, smarty template system and _includes_ folder with environment settings and all files to be included)

**templates** is for [smarty](http://www.smarty.net/) html templates 

**templates_c** should not be touched manually, this gets generated automatically by smarty from templates


Accessing http://localhost/testwebsite.com/admin should show you the admin area access window:

![alt tag] (http://codescms.com/imgs/admin_area.png)

To get in use:
```
u: admin
p: qwerty
```

You should see the empty admin area system with only one Settings section:

![alt tag] (http://codescms.com/imgs/admin_area_settings.png)

You have successfully created a website and you have a CMS for it, time to add pages, but before that you need to convert your existing HTML templates to smarty.

[Next step](https://github.com/ClearWebSolutions/codes/wiki/HTML-templates-setup) will describe how to do it.