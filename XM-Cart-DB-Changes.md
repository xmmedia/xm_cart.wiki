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