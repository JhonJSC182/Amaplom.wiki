## HTML
  - `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### Users
  - `GET /api/users/:id` - Returns user information.
  - `POST /api/users` - Sign up new users.

### Session
  - `GET /api/session` - Restore user session.
  - `POST /api/session` - Log in to user account.

### Products
  - `GET /api/products` - Returns list of products
  - `GET /api/products/:id ` - Returns a specific products

### Cart
  - `POST /api/cart_items` -Adds an item to the cart
  - `DELETE /api/cart_items/:id` - Removes a product from the user's cart

### Reviews
  - `GET /api/reviews` - Returns reviews for products.
  - `GET /api/reviews/:id` - Returns details of a specific product review.
  - `POST /api/reviews` - Adds a new review for a product.
  - `PATCH /api/reviews/:id` - Edits a product review.
  - `DELETE /api/reviews/:id` - Deletes a product review.