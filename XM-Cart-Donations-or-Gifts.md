With some configuration tweaks and view changes, the cart can be used to accept donations & gifts. Here are some of those configuration and view changes:

In `application/config/xm_cart.php` add the following:
```php
	'enable_shipping' => FALSE,
	'enable_tax' => FALSE,
	'enable_sub_total' => FALSE,

	'donation_cart' => TRUE,
	'donation_product_id' => 1,
	'donation_minimum' => 10,

	'continue_shopping_url' => '/donate',
```

In `application/messages/xm_cart.php` add the following:
```php
return array(
	'customer_email_subject_donation' => 'Your donation to :company',
	'admin_email_subject_donation' => 'Donation Received - :order_num',
	'empty_cart' => 'You don\'t have any products in your cart. Please enter the amount of your donation before checking out.',
	'already_processing' => 'The donation you\'ve submitted is already being processed.',
	'already_completed' => 'Your donation has already been completed.',
	'please_checkout' => 'Your donation has not been completed. Please checkout before continuing.',

	'checkout' => array(
		'headers' => array(
			'confirm' => 'Send Your Donation',
		),
		'confirm_your_order' => 'Please confirm your donation.',
		'back_to_cart' => 'Back to Donations',
		'notes_label' => 'Do you have any notes for XYZ? (optional)',
		'complete_order_button' => 'Send My Donation',
		'review_order' => 'Please review your donation before continuing.',
	),
);
```