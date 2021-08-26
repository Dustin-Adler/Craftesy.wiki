## Users

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | primary key               |
| first_name      | string    | not null                  |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on email, to quickly find the account
* index on session_token
A user has_one cart
A user has_many reviews
A user has_many products: this would be in the case that the user is also a seller

## Products 
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary key                    |
| name        | string    | not null, indexed              |
| description | text      | not null                       |
| price       | float     | not null                       |
| seller_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on name, search bar will be looking for items by name
* index on seller_id, foreign key letting us know which seller this item came from.
A product belongs to a seller

## Carts
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary key                    |
| user_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| seller_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* user_id foreign key letting us know who owns the cart
* product_id letting us know what's in the cart
* seller_id so we can distribute money correctly on sale
A cart will belong to a user
A cart has many products
A cart has many sellers: products can come from many different distributers/ creators

## Reviews
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary key                    |
| user_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| rating      | integer   | not null                       |
| body        | text      |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* user_id references the author of the review
* product_id references the product that is being reviewed
A review belongs to a user
A review belongs to a product

# Bonus
## Shops
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | primary key                    |
| user_id       | integer   | not null, indexed, foreign key |
| seller_rating | float     | not null                       |
| bio           | text      | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |
A Shop has_one user: this is the person that is running the shop
A Shop has_many products: all of the things that are for sale from a seller/user