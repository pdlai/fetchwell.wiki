# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
+ `has_many cart_items`
+ `has_many likes`
+ `has_many products through cart_items`


## `cart_items`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `quantity`        | integer   | not null                  |
| `size`            | string    | not null                  |
| `user_id`         | integer   | not null, indexed         |
| `product_id`      | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `user_id` references `users`  
+ `product_id` references `products`  
+ `belongs_to user`
+ `belongs_to product`

## `products`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `gender`             | string    | not null                       |
| `category`           | string    | not null                       |
| `subcategory`        | string    | not null                       |
| `price`              | float     | not null                       |
| `description`        | string    | not null                       |
| `image_url`          | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `has_many carts_items`
+ `has_many reviews`

## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `location`           | string    | not null                       |
| `size_purchased`     | string    |                                |
| `usual_size`         | string    |                                |
| `height`             | string    |                                |
| `weight`             | string    |                                |
| `body_type`          | string    |                                |
| `bust_size`          | string    |                                |
| `overall_fit`        | integer   |                                |
| `rating`             | integer   | not null                       |
| `summary`            | string    | not null                       |
| `description`        | text      | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `product_id`         | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `product_id` references `products`
+ index on `author_id`
+ index on `product_id`
+ `belongs_to author`
+ `belongs_to product`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `review_id`       | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `review_id` references `reviews`
+ index on `[:review_id, :user_id], unique: true`
+ `belongs_to review`
+ `belongs_to user`

// We don't need a separate index for `review_id` or `user_id` because the first index adds it for us.

