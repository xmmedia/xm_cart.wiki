Retrieves the order based on the stored value in `user.last_cart_order_id` and deletes the cart cookie when logging out.

`class Cart`
```php
	/**
	 * Retrieves a users order based on the cookie unique ID or the value stored in `user.last_cart_order_id`.
	 *
	 * @param   boolean  $create              If TRUE, a new cart will be created.
	 * @param   array    $new_order_defaults  Array of defaults to set on the order.
	 *
	 * @return  Model_Cart_Order
	 */
	public static function retrieve_user_order($create = FALSE, array $new_order_defaults = array()) {
		$unique_id = Cart::user_cookie_value_retrieve();
		if (empty($unique_id) && Auth::instance()->logged_in() && ! empty(Auth::instance()->get_user()->last_cart_order_id)) {
			$order = ORM::factory('Cart_Order')
				->where('id', '=', Auth::instance()->get_user()->last_cart_order_id)
				->find();
			if ( ! $order->loaded()) {
				unset($order);
			}

			// only allow access to new orders and those that have been submitted, but not paidec
			if (isset($order) && ! Cart::allow_order_edit($order)) {
				unset($order);
			}

			if (isset($order)) {
				// make sure they own the order
				// it's possible they weren't logged in, but then did login so the order user_id will 0/unset
				if ( ! empty($order->user_id) && Auth::instance()->get_user()->pk() != $order->user_id) {
					unset($order);
				}
			}
		}

		if ( ! isset($order)) {
			$order = parent::retrieve_user_order($create, $new_order_defaults);
		} else {
			Cart::user_cookie_value_set($order->unique_id);
		}

		if ( ! empty($order) && Auth::instance()->logged_in()) {
			$user = ORM::factory('User', Auth::instance()->get_user()->pk());
			if ($user->loaded()) {
				$user->set('last_cart_order_id', $order->pk())
					->is_valid()
					->save();
			}
		}

		return $order;
	}
```

`class Auth_ORM`
```php
	public function logout($destroy = FALSE, $logout_all = FALSE) {
		// if there's a cart cookie, also delete it and display a message
		$cart_unique_id = Cart::user_cookie_value_retrieve();
		if ( ! empty($cart_unique_id)) {
			Cart::user_cookie_delete();
			Message::add('To retrieve your current shopping cart, simply login again on any computer.', Message::$notice);
		}

		return parent::logout($destroy, $logout_all);
	}
```