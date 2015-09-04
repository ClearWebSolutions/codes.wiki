We have created a catalog of bikes in the [Complex Object module tutorial] (https://github.com/ClearWebSolutions/codes/wiki/Complex-Object-module). Lets convert this catalog into an online store.
## Adding module
In your codes Master Area select the `testwebsite.com` and pick a page `bikes.php` it's the page that we use to list all the bikes. Next to the Module click the plus sign and select Store from the dropdown menu.
You will see the following form.

![](http://www.codescms.com/imgs/store_master.png)

This module would create a shopping cart that would be present on each page.

An ability to edit the stock of the products, orders management and PayPal integration.

To avoid code duplication it's good to apply this module to the same page where your products(Complex Object) module is installed.

PayPal access details are located in the `class/base/ShoppingCartBase.php`, by default they are empty and PayPal class applies the test API and details.

_**Products object**_ has a dropdown with all the Complex Object modules you have added to this particular website. We pick `Bikes` which we created in the [previous tutorial](https://github.com/ClearWebSolutions/codes/wiki/Complex-Object-module).

_**Checkout page template**_ is the template that would be used as a checkout page with order details etc.

_**Product options**_ like size and color etc. could be added and stock management would be available for them.
E.g. you can have 2 green Yeti SB6c bikes and 0 black ones, you can add green and black as colors and you'll be able to manage them.

Click Add Module - you have a store.

## CMS area
Lets look at the CMS. Firstly you can see the new Orders menu item was added.

![](http://www.codescms.com/imgs/store_cms_orders.png)

If we go to the bikes management section and go into particular product at the bottom you can see the stock management is added.

![](http://www.codescms.com/imgs/store_cms_stock.png)

You can manage your entire stock and pricing here. It gets updated as orders come in and website could display if the particular items become out of stock.

## Bubble
Going to `testwesbite.com/bikes.php` shows us 2 new bubbles.
One is the shopping cart which you would see on the left, all bubbles located on the left would be present on every page of the website. And you can see that the Complex Object Bikes bubble was added again, because it has the new functionality which you can copy - the order input field for quantity, price, add to cart button or out of stock message. Custom properties could be selected as well. JavaScript alert fires up and tells if the select options combination is out of stock. You can adjust this functionality to do whatever you need, but the logic is already there.

![](http://www.codescms.com/imgs/store_bubbles.png)

If you add item to the cart you can proceed with PayPal checkout or regular checkout. The regular one would
handle the transaction via PayPal as well, but will lead you to your own checkout page.

![](http://www.codescms.com/imgs/store_checkout1.png)

Shopping cart class is using PayPal class as a payment method, you can write your own class and use whichever payment method you want.

## Page code

## Bubble code