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