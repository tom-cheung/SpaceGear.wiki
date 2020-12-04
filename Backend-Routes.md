# Backend Routes 

## HTML 
* `GET /` `StaticPagesController#root`

# API Endpoints 

## `users`
* `GET /api/users/:id` - returns the user information in the users show page and checkout page 
* `POST /api/users` - submits user information for sign up
* `PATCH /api/users` - updates the users information 

## `orders`
* `GET /api/orders/:purchaser_id` - returns all orders for an individual purchaser 
* `POST /api/orders` - creates an order 
* `GET /api/orders/:id` - returns a specific order 
* `PATCH /api/orders/:id` - updates a specific order
* `DELETE /api/orders/:id` - deletes a specific order 

## `products`
* `GET /api/products/:category` - returns all products in that category 
* `GET /api/products/:category/:type` - returns a type of product from a specified category  
* `GET /api/products/:id` - returns a specific product 

## `addresses`
* `GET /api/addresses/:addresser_id` - returns the addresses belonging to a specific user
* `PATCH /api/addresses/:id` - updates a specific address
* `POST /api/addresses` - creates a new address entry 
* `DELETE /api/addresses/:id` - deletes a specific address 

## `payments`
* `POST /api/payments` - creates a new payment 