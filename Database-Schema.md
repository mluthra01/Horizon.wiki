# `users` 

 | column name     | data type | details                   |
  |-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `email`           | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on ` email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
+ `has_many cart_items`

# `products`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null                       |
| `description` | string    | not null                       |
| `category_id` | string    | not null, indexed, foreign key |
| `price`      | float     | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ `category_id` references `categories`
+ index on `category_id`
+ `belongs_to category`
+ `has_many reviews`

# `categories`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`       | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

+ `has_many products`

# `reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed, foreign key     |
| `product_id`  | integer   | not null, indexed, foregin key     |
| `body`        | text      | not null              |
| `rating`      | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

+ `user_id` references `users`
+ `product_id` references `products`
+ `belongs_to user`
+ `belongs_to product`
+ index on `user_id`
+ index on  `product_id`

# `cart_items`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed, foreign key     |
| `product_id`  | integer   | not null, indexed, foreign key     |
| `quantity`    | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

+ `user_id` references `users`
+ `product_id` references `products`
+ `belongs_to user`
+ `belongs_to product`
+ index on `user_id`
+ index on `product_id`


