# Database Schema
## `users`
| column name     | data type | constraints               |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| first_name      | string    | not null                  |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
- index on `email, unique: true`
- index on `session_token, unique: true`


## `products`
| column name  | data type | constraints                    |
|--------------|-----------|--------------------------------|
| id           | bigint    | not null, primary key          |
| name         | string    | not null, indexed              |
| seller_id    | integer   | not null, indexed, foreign key |
| price        | integer   | not null                       |
| description  | string    | not null                       |
| category_id  | bigint    | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
- index on `name`
- index on `seller_id`
- `seller_id` references `users`
- index on `category_id`
- `category_id` references `categories`


## `shopping_carts`
| column name | data type | data type                      |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- index on `user_id`
- `user_id` references `users`


## `cart_products`
| column name | data type | data type                      |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| product_id  | integer   | not null, indexed, foreign key |
| cart_id     | integer   | not null, indexed, foreign key |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- index on `product_id`
- `product_id` references `products`
- index on `cart_id`
- `cart_id` references `carts`


## `reviews`
| column name | data type | data type                      |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| user_id     | bigint    | not null, indexed, foreign key |
| product_id  | bigint    | not null, indexed, foreign key |
| rating      | integer   | not null                       |
| body        | text      |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- index on `reviewer_id`
- `reviewer_id` references `users`
- index on `product_id`
- `product_id` references `products`


## `categories`
| column name | data type | data type                      |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| label       | string    | not null, indexed              |
| name        | string    | not null, indexed              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- index on `label, unique:true`
- index on `name`, unique:true`
