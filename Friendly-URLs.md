Friendly URLs come with codes implemented via Apache `.htaccess` file rewrite engine.
You have to enable hidden files to see `.htaccess` it is located in the root of your website folder.

Once Apache finds this file in your website folder (e.g. `public_html`) it would automatically apply the URL rewrite engine rules.
Some of the rules that are encoded are:
- Language parser, would parse URLs like example.com/en/bar redirecting them to example.com/bar.php?lang=en 
this is required by the multi-language module.
- Removing trailing slashes would parse URLs like example.com/foo/ will redirect to example.com/foo
- no .php extension is required so example.com/foo would display the contents of exmaple.com/foo.php

