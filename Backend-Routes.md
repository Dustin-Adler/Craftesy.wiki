# HTML
* ``GET / StaticPagesController#root``

# API Endpoints
### Users
* ``GET /api/users/:id`` - Get the customer's cart items, payment information, preferences, favorites, ect...
* ``POST /api/users/`` - Create a new user account
* ``PATCH /api/users/`` - Update user account information, payment information
* ``DELETE /api/users/`` - Delete user account

### Session
* ``POST /api/session`` - log in
* ``DELETE /api/session`` - log out

### Products
* ``GET /api/products`` - all products
* ``GET /api/products/:id`` - product show page
* ``POST /api/products`` - create a new product
* ``PATCH /api/products`` - update a product
* ``DELETE /api/products`` - delete a product

### Carts
* ``POST /api/carts/`` - when a customer adds an item to their cart
* ``DELETE /api/carts/`` - when a customer removes something from their cart

### Reviews 
* ``POST /api/:product_id/reviews`` - creates a review
* ``PATCH /api/:product_id/reviews/:id`` - edit a review
* ``DELETE /api/:product_id/reviews/:id`` - delete a review