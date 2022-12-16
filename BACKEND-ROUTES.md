## `HTML`
 + GET /StaticPagesController#root

### `users`
+ `GET /api/users` - users profile
+ `POST /api/users` - sign up
---
### `session`
+ `POST /api/session` - sign in 
+ `DELETE /api/session` - sign out
---
### `products`
+ `GET /api/products` - Display all the products
+ `GET /api/products/:id` - Display individual product
+ `POST /api/products/:id` - Create product
+ `PATCH /api/products/:id` - Update product
+ `DELETE /api/products/:id` - Delete product
---
### `carts`
+ `GET /api/cart/` - Display a cart
+ `POST /api/cart/` - Add products to cart
---
### `cart_items`
+ `PATCH /api/cart_items/:id` - Edit products in the cart
+ `DELETE /api/cart_items/:id` - Remove products in the cart
---
### `comments/review`
+ `GET /api/products/:product_id/reviews` - Display all review of a product
+ `PATCH /api/products/:product_id/reviews/:id` - Edit user's own existing review for the product
+ `POST /api/products/:product_id/reviews` - Write a review
+ `DELETE /api/reviews/:id` - Delete user's own existing review for the product
---
