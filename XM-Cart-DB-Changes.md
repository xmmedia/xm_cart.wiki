### 20140126
Additional Charges changes
```sql
ALTER TABLE  `cart_additional_charge` ADD  `manual_flag` TINYINT( 1 ) UNSIGNED NOT NULL AFTER  `end`;
```