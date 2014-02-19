Adding the XM Cart to an existing Kohana/CL4/XM project/site:

* Add the module and docroot module as git submodules:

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
cd modules/xm_cart && git checkout master && git pull && git checkout kohana_v3.3/master && git pull &&
echo "-- module > XM Cart Docroot" &&
cd ../../html/xm_cart && git checkout master && git pull && git checkout kohana_v3.3/master && git pull &&
cd ../..
```

* Add the module to the top of the module list in `bootstrap.php`:

```php
<?php
	'xm_cart'  => MODPATH . 'xm_cart',    // xm cart
```

* Create the tables. Use the SQL from [create.sql](https://github.com/xmmedia/xm_cart/blob/kohana_v3.3/master/sql/create.sql). Likely put the SQL in a change script file.

* Add the config `application/config/xm_cart.php`. The following is basically a minimum. More config options can be found in [`config/xm_cart.php`](https://github.com/xmmedia/xm_cart/blob/kohana_v3.3/master/config/xm_cart.php).

```php
<?php defined('SYSPATH') or die('No direct script access.');

return array(
	'salt' => '[cart salt]',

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

* Add the `STRIPE_CONFIG` constant to each of the inits: `define('STRIPE_CONFIG', 'live');`

* Add `cart_admin cart_admin` to the `$nav_items` and `$sub_nav_items` var lists in `_private.scss`.

* If you're planning to use https (recommended), you may want to add the following to your `.htaccess` to redirect the user to `https://` when accessing the checkout pages:

```
  RewriteCond %{HTTPS} off
  RewriteCond %{HTTP_HOST} !^dev\.example\.com
  RewriteRule ^(cart/checkout|cart/save_shipping|cart/save_final|cart/complete_order|cart/completed|cart/payment_failed|login) https://www.example.com%{REQUEST_URI} [R=301,L,NE]
```

* If the dev site doesn't have an SSL certificate, you'll want to disable https on the dev site.

```php
<?php
// add the following to your dev config
define('CART_CHECKOUT_HTTPS', FALSE);
// add the following to your production config
define('CART_CHECKOUT_HTTPS', TRUE);

// then in application/config/xm_cart.php add
'checkout_https' => CART_CHECKOUT_HTTPS,
```

* Add the cart pieces of the grunt config:

```js
// in uglify
			xm_cart: {
				files: {
					'html/xm_cart/js/base.min.js':
						[
							'html/xm_cart/js/handlebars.js',
							'html/xm_cart/js/underscore.js',
							'html/xm_cart/js/backbone.js',
							'html/xm_cart/js/jquery.form.js',
							'html/xm_cart/js/base.js'
						],
					'html/xm_cart/js/private.min.js': 'html/xm_cart/js/private.js',
					'html/xm_cart/js/public.min.js':
						[
							'html/xm_cart/js/public/bootstrap.js',
							'html/xm_cart/js/public/models/order.js',
							'html/xm_cart/js/public/models/order_product.js',
							'html/xm_cart/js/public/models/total.js',
							'html/xm_cart/js/public/collections/order_products.js',
							'html/xm_cart/js/public/collections/totals.js',
							'html/xm_cart/js/public/views/add_product.js',
							'html/xm_cart/js/public/views/cart.js',
							'html/xm_cart/js/public/views/cart_product.js',
							'html/xm_cart/js/public/views/totals.js',
							'html/xm_cart/js/public/views/checkout.js',
							'html/xm_cart/js/public/router.js',
							'html/xm_cart/js/public.js'
						]
				}
			}

// in compass
			xm_cart: {
				options: {
					httpPath: '/',
					cssDir: 'html/xm_cart/css',
					sassDir: 'html/xm_cart/css/sass',
					imagesDir: 'html/xm_cart/images',
					httpImagesPath: '/xm_cart/images',
					httpGeneratedImagesPath: '/xm_cart/images',
					javascriptsDir: 'html/xm_cart/js',
					httpJavascriptsPath: '/xm_cart/js',
					outputStyle: 'compressed',
					noLineComments: false,
					importPath: 'html/xm/css/sass'
				}
			}

// in autoprefixer
			xm_cart: {
				expand: true,
				flatten: true,
				src: 'html/xm_cart/css/*.css',
				dest: 'html/xm_cart/css/'
			}
```

Note: The public side of the cart requires functions in [`xm.js`](https://github.com/xmmedia/kohana_module_docroot/blob/kohana_v3.3/master/js/xm.js) and [`ajax.js`](https://github.com/xmmedia/kohana_module_docroot/blob/kohana_v3.3/master/js/ajax.js) inside the XM library. 