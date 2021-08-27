# HTML
* ``GET / StaticPagesController#root``

# API Endpoints
### Users
* ``GET /api/users/:id`` - Get the customer's cart, payment information, preferences, favorites, ect...
* ``POST /api/users/`` - Create a new user account
* ``PATCH /api/users/`` - Update user account information, payment information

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
* ``GET /api/shopping_cart/:id`` - displays the shopping cart all products contained.
* ``POST /api/shopping_cart`` - create shopping cart
* ``PATCH /api/shoppping_cart`` - update shopping cart