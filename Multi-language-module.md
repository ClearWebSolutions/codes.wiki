If you want a website to be available in different languages, it's always hard when you didn't account for that from the start. Codes comes multi-language ready by default. The functionality is hidden and only becomes available when you add the Multi-Language module.

## Adding module
Go to Master Area, select `testwebsite.com` click on `index.php` and plus sign next to the Modules.
In Add Module dropdown select Multi-Language. Add the languages you need.

![](http://www.codescms.com/imgs/ml_add_module.png)

## CMS area
All of your content and modules automatically have the languages we added above. You don't need to change anything in your code.

![](http://www.codescms.com/imgs/ml_cms_pages.png)

and you can manage your languages under the Setting menu of the CMS:

![](http://www.codescms.com/imgs/ml_cms_settings.png)

![](http://www.codescms.com/imgs/ml_cms_languages.png)

additionally you get the Vocabulary module where you can add constants or some often used words, say button labels.
You would translate them in all languages and use inside your code as `$settings->vocabulary.label`

![](http://www.codescms.com/imgs/ml_vocabulary.png)

## Bubble
The bubble is seen not only on the first page, but on any page. Reason is it provides the switch to another language. Just click. Since codes comes with Apache .htaccess it takes care of the URL parsing and redirects and the 
new language-based urls become accessible e.g. `example.com/en/foo` will display the contents of `example.com/foo.php?lang=en`

![](http://www.codescms.com/imgs/ml_bubbles.png)

## Page code
You won't see any changes in the page code either. The language management happens in `class/base/Settings.php` class which gets initialized for every page.

## Bubble code
Since the language switcher is a broad feature that touches every page of the website you should move the language switching code to the `header.tpl` and make it accessible on every page.
```
{section name=i loop=$settings->languages|@count}
<a href="javascript:" class="language_switcher {if $settings->language==$settings->languages[i].id}selected{/if}" lid="{$settings->languages[i].id}">{$settings->languages[i].id}</a>
{/section}
```