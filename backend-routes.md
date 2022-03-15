# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `cart`
+ `GET /api/cart` - returns relevant products in cart
+ `DELETE /api/cart/:id` - remove a cart item

### `products`
+ `GET /api/products` - returns relevant products (filtered by `data`/`params`)
+ `GET /api/products/:id` - returns product
+ `POST /api/products/:id` - adds product to the cart

### `reviews`
+ `POST /api/products/:id/new` - creates a review

