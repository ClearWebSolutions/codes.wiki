We have created a catalog of bikes in the [Complex Object module tutorial] (https://github.com/ClearWebSolutions/codes/wiki/Complex-Object-module). Let's convert this catalog into an online store.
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
Let's look at the CMS. Firstly you can see the new Orders menu item was added.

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

Shopping cart class is using PayPal class as a payment method, but you can write your own payment method class and use it instead.

## Page code
Let's look at the `bikes.php` page code.
Pretty much nothing changed there.

In the `header.php` a small change was done:
```
$cart = new ShoppingCart();
$smarty->assign_by_ref("cart",$cart);
```
Shopping cart class instance created and passed to smarty. It uses sessions to store shopping cart contents.

## Bubble code
Let's start with moving the shopping cart bubble to the top of page. 
In the `testwebsite.com/templates/header.tpl` the shopping cart bubble template was added.
```
{include file='codes/store_shopping_cart.tpl'}
```
inside we can find this code:
```
Items in cart: <span class="sc_items_ttl">{$cart->getTotalItems()}</span><br/>
Total price: $<span class="sc_price_ttl">{$cart->getTotal()}</span><br/><br/>
```
that's all we need to move it to the page's `header.tpl` and comment out the bubble include.
```
<div class="shopping_cart">
	<span class="sc_items_ttl">{$cart->getTotalItems()}</span> - $<span class="sc_price_ttl">{$cart->getTotal()}</span> <a href="#">my cart</a>
</div>
```
the result could be seen below, I assume you'll have a beautiful design for it already in place in your templates. But this is just for illustration purposes.

![](http://www.codescms.com/imgs/store_header.png)

Now let's modify the `bike.tpl` to include the "Add to cart" button and options form with colors, quantity and size.
We just need to open `testwebsite.com/templates/codes/store_add2cart.tpl` and add it's content to the appropriate place in our bike details page template (`bike.tpl`).
````
	{assign var="id" value=$bikes->id}
	{assign var="stock" value=$cart->loadStock($id)}

	<div class="store_options">

		{if $stock->unique_options.color|@count}
		color
		<select option="color" pid="{$id}">
				{section name=option loop=$stock->unique_options.color|@count}
						<option {if $stock->entries[0].color==$stock->unique_options.color[option]}selected="selected"{/if}>{$stock->unique_options.color[option]}</option>
				{/section}
		</select><br/>
		{/if}

			{if $stock->unique_options.size|@count}
		size
		<select option="size" pid="{$id}">
				{section name=option loop=$stock->unique_options.size|@count}
						<option {if $stock->entries[0].size==$stock->unique_options.size[option]}selected="selected"{/if}>{$stock->unique_options.size[option]}</option>
				{/section}
		</select><br/>
		{/if}

			

	</div>
	<div class="store_qty">Quantity: <input type="text" id="qty{$id}" class="qty" pid="{$id}" value="1"/></div>
	<div class="store_price">$<span id="ttl_price{$id}">{$stock->entries[0].price}</span></div>
	<div class="store_add">
		{if $stock->qty}<a href="javascript:" class="add2cart" pid="{$id}">Add to cart</a>{else}Out of Stock{/if}
	</div>
	<input type="hidden" id="price{$id}" value="{$stock->entries[0].price}"/>
```
First line is all that needs to be changed everything else is just a copy from `store_add2cart.tpl` since our cart is defined in `header.php` we always have it's instance in any template. And we just need to assign the `$id` to the bike we are displaying like shown below.
```
{assign var="id" value=$bikes->id}
```

![](http://codescms.com/imgs/store_bike_details.png)

I hope your design looks better :)

If you click "Add to cart" link now the header shopping cart automatically gets updated.

Next thing we need to do is to create the shopping cart page itself, I assume you have some template that shows how you want that page to look. Let's create the page `cart.php` and assign it to render the `cart.tpl` template like this:
```
<?php
include("header.php");

$smarty->assign("page","cart");

$smarty->display("cart.tpl");
?>
```
In `cart.tpl` copy the code from `testwebsite.com/templates/codes/store_shopping_cart.tpl` 
```
{section name=i loop=$cart->items|@count}
			<div class="sc_item" pid="{$cart->items[i]->product->id}">
				<a href="bikes.php?bikes_id={$cart->items[i]->product->id}"><img src="{$cart->items[i]->product->galleries.0->imgs.0.url.admin}" border="0"/></a><br/>
				<a href="bikes.php?bikes_id={$cart->items[i]->product->id}">{$cart->items[i]->product->title}</a><br/>
				<div class="sc_details">
					{section name=j loop=$cart->items[i]->options|@count}
						{$cart->items[i]->options[j].name|ucfirst}: {$cart->items[i]->options[j].value}
						<br/>
					{/section}
					<a href="javascript:" class="sc_delete" pid="{$cart->items[i]->product->id}">Delete item</a>
					<input type="text" value="{$cart->items[i]->qty}" class="sc_qty" pid="{$cart->items[i]->product->id}" original="{$cart->items[i]->qty}" sci="{$smarty.section.i.index}"/>x $<span class="sc_item_price" pid="{$cart->items[i]->product->id}">{$cart->items[i]->price}</span> <b>= $<span class="sc_item_ttl" pid="{$cart->items[i]->product->id}">{$cart->items[i]->price*$cart->items[i]->qty}</span></b>
				</div>
			</div>
		{/section}
		<div class="sc_total">
			TOTAL: $<span class="sc_ttl">{$cart->getTotal()}</span><br/><br/>
			<a href="store.api.php?action=CheckOut" class="btn">Checkout</a><br/><br/>
			- or -<br/><br/>
			<a href="store.api.php?action=ExpressPayPalCheckout"><img src="https://www.paypal.com/en_US/i/btn/btn_xpressCheckout.gif"/></a><br/>
		</div>
```
Finally add the link to `cart.php` in your header where you already added "my cart" link text.
This becomes your cart details page where person can see what he ordered and proceed to checkout.

![](http://www.codescms.com/imgs/store_sc.png)

Clicking the PayPal button will redirect to PayPal where the user can finish his transaction.
However if you want to handle it on your website with PayPal handling it on background few more steps need to be done.

Update the checkout template which we assigned during Store module adding.
Open `testwebsite.com/templates/codes/store_checkout.tpl` and this `testwebsite.com/templates/codes/store_review_order.tpl`. Copy them to your `checkout.tpl` with the following condition:
```
{if $page == 'review_order'}
  store_review_order.tpl code here
{else}
  store_checkout.tpl code here
{/if}
```
After clicking checkout button you will see the checkout page:

![](http://www.codescms.com/imgs/store_checkout.png)

and after clicking Continue you will see the Review your order page:

![](http://www.codescms.com/imgs/store_review.png)

Clicking the Place Order would finish the checkout process and return the "thank you" or error message.
The way those messages are handled is up to you.
To go through the transaction you can use sandbox.paypal.com register there and read how it works in `testwebsite.com/class/base/PayPal.php` class you have all the PayPal test API credentials which after testing you can replace with the ones of your client.

Let's go back to the `testwebsite.com/admin/` and Look at the Orders. You can see a new order was added:

![](http://www.codescms.com/imgs/store_orders.png)

and clicking the details icon will display more deails about the order:

![](http://www.codescms.com/imgs/store_order_details.png)

We did a lot of copy pasting, it was designed this way, to give you full freedom in your website design. So you would just copy paste the components you want into your already created HTML templates from the bubbles templates we provide. This way your integration with design happens very smooth and you can always refer to the bubbles code to see how thing are coded to be displayed. Having a set template and modifying it doesn't give you such a freedom in your design or requires weeks of efforts to make something look like it was part of your design. I made a few hundred websites with codes and I always finish essential job in one day, so later on I can concentrate only on unique features and work to code them.