We have created a catalog of bikes in the [Complex Object module tutorial] (https://github.com/ClearWebSolutions/codes/wiki/Complex-Object-module). Lets convert this catalog into an online store.
## Adding module
In your codes Master Area select the `testwebsite.com` and pick a page `bikes.php` it's the page that we use to list all the bikes. Next to the Module click the plus sign and select Store from the dropdown menu.
You will see the following form.
![](store_master.png)

A short description is already there.
This module would create a shopping cart that would be present on each page.

An ability to edit the stock of the products, orders management and PayPal integration(both express and regular checkout).

To avoid code duplication it's good to apply this module to the same page where your products(Complex Object) module is installed.

PayPal access details are located in the class/base/ShoppingCartBase.php, by default they are empty and PayPal class applies the test API and details.

_**Products object**_ has a dropdown with all the Complex Object modules you have added to this particular website. We pick Bikes which we created in the [previous tutorial](https://github.com/ClearWebSolutions/codes/wiki/Complex-Object-module).

_**Checkout page template**_ is the template that would be used as a checkout page with order details etc.

_**Product options**_ like size and color etc. could be added and stock management would be available for them.
E.g. you can have 2 green Yeti SB6c bikes and 0 black ones, you can add green and black as colors and you'll be able to manage them.

Adding a module is done.

## CMS area
Lets look at the CMS. Firstly you can see the new Orders menu item was added.

![](store_cms_orders.png)

If we go to the bikes management section and go into particular product at the bottom you can see the stock management is added.

![](store_cms_stock.png)

## Bubble
Going to `testwesbite.com/bikes.php` shows us 2 new bubbles.
One is the shopping cart which you would probably copy and include in the header, so it would be accessible from every page of the website.


## Page code

## Bubble code