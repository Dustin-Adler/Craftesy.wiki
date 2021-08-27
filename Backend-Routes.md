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
* ``GET /api/carts/:id`` - displays all items in a users cart.
* ``POST /api/carts/`` - create new cart
* ``PATCH /api/carts/`` - add and remove items from a cart
* ``DELETE /api/carts/