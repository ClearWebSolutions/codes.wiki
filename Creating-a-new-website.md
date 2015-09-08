Once you've installed the codes system you want to start using it.
First step is creating a new website.

Launch your webserver and reach out to `http://localhost/codes/` assuming you run your LAMP server on localhost.
If you have completed the [installation instructions](https://github.com/ClearWebSolutions/codes) properly you should see the main screen:

![codes codesCMS MasterArea] (http://codescms.com/imgs/1.png)

In top right corner click 'new website' link and fill in the website name (e.g. `testwebsite.com`) and database name
(e.g. `testwebsite`), let's keep the DB_PREFIX empty.

![codes codesCMS new website dialog] (http://codescms.com/imgs/new_website.png)

You should see this once you are done:

![codes codesCMS website view] (http://codescms.com/imgs/new_website2.png)

What it does is:

1. creates a new folder in your webserver with the name you entered as a website name

2. creates a new database with the database name you have provided with about 5 tables that are essential for the codesCMS system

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


Accessing `http://localhost/testwebsite.com/admin` should show you the admin area access window:

![codes codesCMS website's CMS area] (http://codescms.com/imgs/admin_area.png)

To log in use:
```
u: admin
p: qwerty
```

You should see the empty admin area CMS with only one Settings section:

![codes codesCMS website CMS settings] (http://codescms.com/imgs/admin_area_settings.png)

You have successfully created a website and you have a CMS for it, time to add pages, but before that you need to convert your existing HTML templates to smarty.

[Next step](https://github.com/ClearWebSolutions/codes/wiki/HTML-templates-setup) will describe how to do it.