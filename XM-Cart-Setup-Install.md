Adding the XM Cart to an existing Kohana/CL4/XM project/site:

1. Add the module and docroot module as git submodules:
```bash
#!/bin/bash
# add the submodules
git submodule add git@github.com:xmmedia/xm_cart.git modules/xm_cart
git submodule add git@github.com:xmmedia/xm_cart_docroot.git html/xm_cart
git submodule init

# checkout the kohana_v3.3/master branch
echo "-- submodule init & update" &&
git submodule init && git submodule update &&
echo "-- module > XM Cart" &&
cd modules/xm_cart && git checkout master && git pull && git checkout kohana_v3.3/master &&
echo "-- module > XM Cart Docroot" &&
cd ../../html/xm_cart && git checkout master && git pull && git checkout kohana_v3.3/master &&
cd ../..
```
2. Add the module to the top of the module list in `bootstrap.php`:
```php
<?php
	'xm_cart'  => MODPATH . 'xm_cart',    // xm cart
```
3. Create the tables. Use the SQL from [create.sql](https://github.com/xmmedia/xm_cart/blob/kohana_v3.3/master/sql/create.sql). Likely put the SQL in a change script file.
4. Add the admin menu to the menu inside the project (`application/views/base/header.php`). The menu can be found in [`views/base/header.php`](https://github.com/xmmedia/xm_cart/blob/kohana_v3.3/master/views/base/header.php) of the module.
5. Add the config `application/config/xm_cart.php`. The following is basically a minimum. More config options can be found in [`config/xm_cart.php`](https://github.com/xmmedia/xm_cart/blob/kohana_v3.3/master/config/xm_cart.php).
```php
<?php defined('SYSPATH') or die('No direct script access.');

return array(
	'administrator_email' => array(
		'email' => 'email@example.com',
		'name' => 'Cart Admin',
	),

	'payment_processor_config' => array(
		'stripe' => array(
			'test' => array(
				'secret_key' => '',
				'publishable_key' => '',
			),
			'live' => array(
				'secret_key' => '',
				'publishable_key' => '',
			),
		),
	),
);
```
6. Add the `STRIPE_CONFIG` constant to each of the inits: `define('STRIPE_CONFIG', 'live');`
7. Add `cart_admin cart_admin` to the `$nav_items` and `$sub_nav_items` var lists in `_private.scss`.

Note: The public side of the cart requires functions in [`xm.js`](https://github.com/xmmedia/kohana_module_docroot/blob/kohana_v3.3/master/js/xm.js) and [`ajax.js`](https://github.com/xmmedia/kohana_module_docroot/blob/kohana_v3.3/master/js/ajax.js) inside the XM library. This can be done by adding the following to the top of `public.js`:
```javascript
//@codekit-prepend "../xm/js/xm.js";
//@codekit-prepend "../xm/js/ajax.js";
```