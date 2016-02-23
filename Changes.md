### 20160222 - Adding Transfer Storage
```sql
CREATE TABLE `cart_transfer` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `transfer_id` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `date` date NOT NULL,
  `data` longtext COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `transfer_id` (`transfer_id`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `cart_transfer_transaction` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `transfer_id` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `stripe_id` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `data` text COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`id`),
  KEY `transfer_id` (`transfer_id`),
  KEY `stripe_id` (`stripe_id`)
) ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```

### 20140907 - Shipping/Tax/Additional Charges Methods Name Change
Changed the following method names, all in `Model_Order`:
* `calculate_shipping` to `apply_shipping`
* `calculate_taxes` to `apply_taxes`
* `calculate_additional_charges` to `apply_additional_charges`

Because this makes more sense to actually what they are doing (they also calculate, but in the end, they apply the change directly to the sub total).

### 20140626 - Changing to Gulp
See the [XM Module Change log](https://github.com/xmmedia/kohana_module/wiki/Update-Change-Guide#20140626---changing-to-gulp-removing-compass-sourcemaps) for the changes. The setup/config has the [exact data](/xmmedia/xm_cart/wiki/Setup-Install) to put in the `gulpfile.js`.

### 20140613 - Salt & View Past Orders (Private Link)
The ability to view past orders (any order that's comes after the update) has been added. Every email that gets sent out includes a link to view the order (minus the shipping & billing information when not logged in). To do this, the `salt` is now required in `application/config/xm_cart.php`.

### 20140605 - Inventory
The cart can now display the available inventory for each item. To enable, set `'show_inventory'` to `TRUE` in the config and set `cart_product.inventory_available` to the quantity currently available.
```sql
ALTER TABLE `cart_product` ADD `inventory_available` INT NOT NULL;
```
If there's a need to warn customers regarding limited stock before checking out, the best place to do this is within `Cart::pre_checkout()`

### 20140531 - View Product Links in the Cart
Added view products links in the cart. By default they'll go back the continue shopping URL.

### 20140531 - Adding Product Part Number & Photo
Adding the option to have a part number and/or photo displays in the cart view and emails.
```sql
-- add the fields to the cart_product table
ALTER TABLE `cart_product` ADD `part_number` VARCHAR( 20 ) NOT NULL AFTER `expiry_date`;
ALTER TABLE `cart_product` ADD `photo_filename` VARCHAR( 250 ) NOT NULL;

-- pull the part number from the product table
-- **** GOOD CHANCE THIS ISN'T NEEDED ****
UPDATE `cart_product`, `product`
    SET `cart_product`.`part_number` = `product`.`part_number`
    WHERE `cart_product`.`id` = `product`.`cart_product_id`;
```
To disable the part number display: `'show_product_part_number' => FALSE`  
To disable the photo display: `'show_product_photo' => FALSE`

### 20140530 - Adding Order Refunds & Cancellation
Along with this addition of refunds and order cancel, the payment tables have been renamed to "transaction", such as `cart_order_payment` to `cart_order_transaction`.
```sql
-- rename tables
RENAME TABLE `cart_order_payment` TO `cart_order_transaction`;
RENAME TABLE `cart_order_payment_log` TO `cart_order_transaction_log`;

-- changes to tables
-- add transaction type
ALTER TABLE `cart_order_transaction` ADD `type` TINYINT( 2 ) UNSIGNED NOT NULL COMMENT '1 = Charge, 2 = Refund' AFTER `payment_processor`;
-- change transaction status
ALTER TABLE `cart_order_transaction` CHANGE `status` `status` TINYINT( 2 ) UNSIGNED NOT NULL COMMENT '1 = In Progress, 2 = Successful, 3 = Denied, 4 = Error';
-- remove date refunded
ALTER TABLE `cart_order_transaction` DROP `date_refunded`;
-- add user id
ALTER TABLE `cart_order_transaction` ADD `user_id` INT UNSIGNED NOT NULL AFTER `date_completed`;

-- change transaction status
ALTER TABLE `cart_order_transaction_log` CHANGE `status` `status` TINYINT( 2 ) UNSIGNED NOT NULL COMMENT '1 = In Progress, 2 = Successful, 3 = Denied, 4 = Error';
-- changing field name for table name change
ALTER TABLE `cart_order_transaction_log` CHANGE `cart_order_payment_id` `cart_order_transaction_id` INT( 10 ) UNSIGNED NOT NULL;

-- removing amount paid from order
ALTER TABLE `cart_order` DROP `amount_paid`;

-- moving payment processor fee to transaction
ALTER TABLE `cart_order` DROP `payment_processor_fee`;
ALTER TABLE `cart_order_transaction` ADD `payment_processor_fee` DECIMAL( 10, 2 ) NOT NULL AFTER `amount`;

-- adding refund total to order
ALTER TABLE `cart_order` ADD `refund_total` DECIMAL( 10, 2 ) NOT NULL AFTER `grand_total`;

-- tweaking some indexes
ALTER TABLE `cart_order` DROP INDEX `status_id`,
	ADD INDEX `status` ( `status` );
ALTER TABLE `cart_order` DROP INDEX `date_expired`,
	ADD INDEX `expiry_date` ( `expiry_date` );
ALTER TABLE `cart_order` DROP INDEX `invoice`,
	ADD INDEX `order_num` ( `order_num` );

ALTER TABLE `cart_order_transaction` DROP INDEX `expiry_date`,
	ADD INDEX `main` ( `expiry_date` , `cart_order_id` , `date_attempted` , `date_completed` ),
	ADD INDEX `status_type` ( `cart_order_id` , `type` , `status` , `expiry_date` , `date_completed` );
ALTER TABLE `cart_order_transaction_log` ADD INDEX ( `cart_order_transaction_id` , `timestamp` ) ;

-- set all existing transactions to charge (ie, not refund)
UPDATE `cart_order_transaction` SET `type` = 1; -- charge
```

### 20140528
Added 3 new config options related to logging in before checking out and registering after:
* `offer_login` Default `TRUE` – gives the user the option to login, register or continue as guest before the get to the checkout page.
* `offer_register_after` Default `TRUE` – gives the user the option to register after they've checked out. The last order ID is stored in the session at `xm_cart.last_order_id` and can be loaded using `Cart::last_order()` to allow use of the values on a registration form.
* `register_uri` Default `/register` – setting this to a falsy value will disable the registration option before checkout. The value is required for both the login and register after options.

### 20140527
Changed buttons throughout cart to `<button>` (from `<input type="button">`).  
Also changed the headers on the checkout page to `<h3>` (from `<p><strong>`).

### 20140524
* Added the cart view page, linked from the summary.
* Removed the "Empty Cart" link from the summary and adjusted some of the formatting within the summary.
* Other changes were also made to the links on the cart view and cart on the checkout page (including the removal of "Empty Cart" on the checkout page). These may need to be adjusted for donation carts.

### 20140523
Added method to load the user's address from their account before checkout by calling the method: `Cart::load_user_address($order)`   
[Commit](/xmmedia/xm_cart/commit/61652e638c4090489d31de6bee41e18592e15e6e)

### 20140523
The order is reloaded from DB after calculating totals (`Model_Cart_Order::calculate_totals()`) to ensure we've got exactly what's in the DB, specifically the rounded values. Also force rounding the Stripe amount before sending to Stripe.   
[Commit](/xmmedia/xm_cart/commit/90064f4bcf814e2da5fbb0d51b14e9889879fb0e)

### 20140520
Remove the shipping `display_order` field since it's not going to be used. (Instead the cheapest shipping rate will be used.)
```sql
ALTER TABLE `cart_shipping` DROP `display_order`;
```

### 20140518
Separated the cart private JS files into 3 separate files: order, shipping and tax and put them inside the `admin` folder. This requires changing the `Gruntfile.js` to:
```js
'html/xm_cart/js/admin/order.min.js': 'html/xm_cart/js/admin/order.js',
'html/xm_cart/js/admin/shipping.min.js': 'html/xm_cart/js/admin/shipping.js',
'html/xm_cart/js/admin/tax.min.js': 'html/xm_cart/js/admin/tax.js',
```
Replacing the line:
```js
'html/xm_cart/js/private.min.js': 'html/xm_cart/js/private.js',
```

### 20140414
Replaced the stripe config option for the charge description with `Model_Order::stripe_charge_description()`. It defaults to `Payment for [order number]`.

### 20140413
Increasing the length of the ID field where the transaction ID is stored from Stripe.
```sql
ALTER TABLE  `cart_order_payment` CHANGE  `transaction_id`  `transaction_id` VARCHAR( 255 ) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL;
```

### 20140410
The cart config is now on the completed pages. If `Controller_XM_Cart::action_completed()` has been overridden, the countries also need to be passed to the view.
```php
<?php echo View::factory('cart/config')->set($kohana_view_data); ?>
```   
[Commit](/xmmedia/xm_cart/commit/a48404c763d49c4d633e9e4d908a64b0d1b58291)

### 20140218
Adding the cart order unique ID. Sets the unique ID on all existing orders to the record ID. Also set the cookie salt in the cart config.
```sql
ALTER TABLE `cart_order` ADD `unique_id` CHAR( 40 ) NOT NULL AFTER `expiry_date`;
UPDATE `cart_order` SET `unique_id` = `id`;
ALTER TABLE `cart_order` ADD INDEX `unique_id` ( `expiry_date` , `unique_id` );
```

### 20140128
Adding `donation_cart_flag` to `cart_order`.
```sql
ALTER TABLE `cart_order` ADD `donation_cart_flag` TINYINT( 1 ) UNSIGNED NOT NULL AFTER `order_note`;
```

### 20140126
Adding `quantity` to `cart_order_additional_charges`.
```sql
ALTER TABLE `cart_order_additional_charge` ADD `quantity` SMALLINT UNSIGNED NOT NULL AFTER `display_name`;
```