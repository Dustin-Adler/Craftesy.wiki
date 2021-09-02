## ``users``

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| ``id``              | integer   | primary key               |
| ``first_name``      | string    | not null                  |
| ``email``           | string    | not null, indexed, unique |
| ``session_token``   | string    | not null, indexed, unique |
| ``password_digest`` | string    | not null                  |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |
* index and uniqueness on ``email``, to quickly find the account, and make sure that each user has one clearly defined account.
* index and uniqueness on ``session_token``, quickly validate the user and make sure that we don't have two or more accounts sharing info accidentally.
* _A user has_one cart_
* _A user has_many reviews_
* _A user has_many products: this would be in the case that the user is also a seller_

## ``products`` 
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | primary key                    |
| ``name``        | string    | not null, indexed              |
| ``description`` | text      | not null                       |
| ``price``       | float     | not null                       |
| ``seller_id``   | integer   | not null, indexed, foreign key |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
* index on ``name``, search bar will be looking for items by name
* index on ``seller_id``, foreign key referencing ``users``
* _A product belongs to a seller_

## ``carts``
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | primary key                    |
| ``shopper_id``     | integer   | not null, indexed, foreign key |
| ``product_id``  | integer   | not null, indexed, foreign key |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
* ``shopper_id`` foreign key referencing ``users``
* ``product_id`` foreign key referencing ``products``
* _A cart will belong to a user_
* _A cart has many products_
* _A cart has many sellers through product's seller: products can come from many different distributers/ creators_

## ``reviews``
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| ``id``          | integer   | primary key                    |
| ``author_id``     | integer   | not null, indexed, foreign key |
| ``product_id``  | integer   | not null, indexed, foreign key |
| ``rating``      | integer   | not null                       |
| ``body``        | text      |                                |
| ``created_at``  | datetime  | not null                       |
| ``updated_at``  | datetime  | not null                       |
* ``author_id`` references ``users``
* ``product_id`` references ``products``
* _A review belongs to a user_
* _A review belongs to a product_

# Bonus
## ``shops``
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| ``id``            | integer   | primary key                    |
| ``owner_id``       | integer   | not null, indexed, foreign key |
| ``seller_rating`` | float     | not null                       |
| ``bio``           | text      | not null                       |
| ``created_at``    | datetime  | not null                       |
| ``updated_at``    | datetime  | not null                       |
* ``owner_id`` references ``users``
* _A Shop has_one user: this is the person that is running the shop_
* _A Shop has_many products: all of the things that are for sale from a seller/user_