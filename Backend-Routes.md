# HTML
* ``GET / StaticPagesController#root``

# API Endpoints
### Users
* ``GET /api/users/:id`` - Get the customer's preferences, favorites, and edit profile button
* ``POST /api/users/`` - Create a new user account
* ``PATCH /api/users/`` - Update user account information, payment information
* ``DELETE /api/users/`` - Delete user account

### Session
* ``POST /api/session`` - log in
* ``DELETE /api/session`` - log out

### Products
* ``GET /api/products`` - all products and search
* ``GET /api/products/:id`` - show page with additional pictures, a description, and reviews of the product
* ``POST /api/products`` - create a new product **_bonus for shops_**
* ``PATCH /api/products`` - update a product **_bonus for shops_**
* ``DELETE /api/products`` - delete a product **_bonus for shops_**

### Carts
* ``POST /api/carts/`` - when a customer adds an item to their cart
* ``DELETE /api/carts/`` - when a customer removes something from their cart

### Reviews 
* ``POST /api/:product_id/reviews`` - creates a review
* ``PATCH /api/:reviews/:id`` - edit a review
* ``DELETE /api/:reviews/:id`` - delete a review