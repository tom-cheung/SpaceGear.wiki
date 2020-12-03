Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null (when creating orders), indexed         |
| `last_name`       | string    | not null (when creating orders), indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `first_name`
* index on `last name`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `orders`

| column name | data type | details                |
|-------------|-----------|------------------------|
| `id`        | integer   | not null, primary key  |
| `purchaser_id`| integer   | not null, indexed    |
| `product_id`  | integer   | not null, array: true, indexed      |
| `address_id`  | integer   | not null, indexed      |
| `payment_id`  | integer   | not null               |
| `total`       | integer   | not null               |
| `created_at`  | datetime  | not null               |
| `updated_at`  | datetime  | not null               |

* `purchaser_id` references `users`
* `product_id` references `products`
* `address_id` references `addresses`
* `payment_id` references `payments`
* array: true for `product_id` to hold multiple `product_id's`

## `products`

| column name  | data type | details                  |
|--------------|-----------|------------------------  |
| `id`           | integer   | not null, primary key  |
| `product_name` | string    | not null               |
| `category`     | string    | not null, indexed      |
| `type`         | string    | not null, indexed      |
| `color`        | string    | not null, indexed      |
| `size`         | string    | not null, indexed      |
| `price`        | integer   | not null, indexed      |
| `description`  | text      | not null               |
| `created_at`   | datetime  | not null               |
| `updated_at`   | datetime  | not null               |

* index on `category`
* index on `type`
* index on `color`
* index on `size`
* index on `price`
* [:product_name, :category, :type, :color, :size] unique true 
* uniqueness: {scope: :product_name, :category, :type, :color, :size}

## `addresses`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `addresser_id`| integer   | not null, indexed, foreign key |
| `address`     | string    | not null (when creating orders)|
| `city`        | string    | not null (when creating orders)|
| `phone`       | string    | not null (when creating orders)|
| `country`     | string    | not null (when creating orders)|
| `zipcode`     | string    | not null (when creating orders)|
| `state`       | string    | not null (when creating orders)|
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `addresser_id` references `users`
* index on `addresser_id`

## `payments`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `payee_id`       | integer   | not null, indexed, foreign key |
| `billing_address_id`    | integer  | not null, indexed, foreign key |
| `card_number`   | integer   | not null, indexed, unique      |
| `card_owner`    | string    | not null                       |
| `expiration`    | datetime  | not null                       |
| `security_code` | integer   | not null                       |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `payee_id` references `users`
* `billing_address_id` references `addresses`
* encrypt `card_number`, `card_owner`, `expiration`, `security_code`

## `shopping_carts` table TBD

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `shopper_id`  | integer   | not null, foreign key          |
| `product_id`  | integer   | not null, foreign key          |
| `quantity`    | integer   | not null, foreign key          |
| `total`       | integer   | not null, foreign key          |

* `shopper_id` references `users`
* `product_id` references `products`

// store shopping cart in session while users are not logged in, write to DB when users are logged in. 