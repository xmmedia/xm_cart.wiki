### 20140218
Adding the cart order unique ID. Sets the unique ID on all existing orders to the record ID. Also set the cookie salt in the cart config.
```sql
ALTER TABLE  `cart_order` ADD  `unique_id` CHAR( 40 ) NOT NULL AFTER  `expiry_date`;
UPDATE `cart_order` SET `unique_id` = `id`;
ALTER TABLE  `cart_order` ADD UNIQUE  `unique` (  `expiry_date` ,  `unique_id` );
```

### 20140128
Adding `donation_cart_flag` to `cart_order`.
```sql
ALTER TABLE  `cart_order` ADD  `donation_cart_flag` TINYINT( 1 ) UNSIGNED NOT NULL AFTER  `order_note`;
```

### 20140126
Adding `quantity` to `cart_order_additional_charges`.
```sql
ALTER TABLE  `cart_order_additional_charge` ADD  `quantity` SMALLINT UNSIGNED NOT NULL AFTER  `display_name`;
```