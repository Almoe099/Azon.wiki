# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_one cart`
* `has_many reviews`
* `has_many_products through cart`

## `products`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed, unique      |
| `price`       | float     | not null                       |
| `brand`       | string    | not null                       |
| `color`       | string    | not null                       |
| `category`    | string    | not null                       |
| `dimensions`  | string    | not null                       |
| `weight`      | string    | not null                       |
| `description` | text      | not null                       |
| `cart_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `name, unique: true`
* `belongs_to cart`
* `has_many reviews`

## `cart`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `quantity`   | integer   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references `users`
* `product_id` references `products`
* `belongs_to user`
* `has_many products`

## `reviews`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `title`      | string    | not null                       |
| `comment`    | string    | not null                       |
| `rating`     | integer   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references `users`
* `product_id` references `products`
* `belongs_to user`
* `belongs_to product`


