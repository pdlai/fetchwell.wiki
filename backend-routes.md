# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `cart_items`
+ `GET /api/cart_items` - returns relevant products in cart
+ `DELETE /api/cart_items/:id` - remove a cart item
+ `POST /api/cart_items/` - adds product to the cart
+ `PATCH /api/cart_items/:id` - increase or decrease the quantity of the product

### `products`
+ `GET /api/products` - returns relevant products (filtered by `data`/`params`)
+ `GET /api/products/:id` - returns product

### `reviews`
+ `POST /api/reviews` - creates a review

### `likes`
+ `POST /api/likes` - creates a like
+ `DELETE /api/likes` - deletes a like



