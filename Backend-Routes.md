# Backend Routes 

## HTML 
* `GET /` `StaticPagesController#root`

# API Endpoints 

## `users`
* `GET /api/users/:id` - returns the user information in the users show page and checkout page 
* `POST /api/users` - submits user information for sign up
* `PATCH /api/users` - updates the users information 

## `products`
* `GET /api/products` - returns all products
* `GET /api/products/:id` - returns a specific product 

## `categories`
* `GET /api/categories` - returns all categories

## `types`
* `GET /api/types` - returns all types 

## `orders`
* `POST /api/orders` - creates an order 
* `GET /api/orders/:id` - returns a specific order 
* `PATCH /api/orders/:id` - updates a specific order
* `DELETE /api/orders/:id` - deletes a specific order 



## `addresses`
* `PATCH /api/addresses/:id` - updates a specific address
* `POST /api/addresses` - creates a new address entry 
* `DELETE /api/addresses/:id` - deletes a specific address 

## `payments`
* `POST /api/payments` - creates a new payment 