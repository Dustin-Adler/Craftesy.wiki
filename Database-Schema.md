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
* _A user has_one cart_
* _A user has_many reviews_
* _A user has_many products: this would be in the case that the user is also a seller_

## Products 
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary key                    |
| name        | string    | not null, indexed              |
| description | text      | not null                       |
| category    | string    | not null, included in [...categories], indexed |
| price       | float     | not null                       |
| seller_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on name, search bar will be looking for items by name
* index on seller_id, foreign key referencing the user that owns the shop this item came from
* index on category name to find all products of a similar category
* _A product belongs to a seller_

## Carts
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary key                    |
| shopper_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| seller_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* shopper_id foreign key referencing the user who owns the cart
* product_id letting us know what's in the cart
* seller_id so we can distribute money correctly on sale
* _A cart will belong to a user_
* _A cart has many products_
* _A cart has many sellers: products can come from many different distributers/ creators_

## Reviews
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary key                    |
| author_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| rating      | integer   | not null                       |
| body        | text      |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* author_id references the user that wrote the review
* product_id references the product that is being reviewed
* _A review belongs to a user_
* _A review belongs to a product_

# Bonus
## Shops
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | primary key                    |
| owner_id       | integer   | not null, indexed, foreign key |
| seller_rating | float     | not null                       |
| bio           | text      | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |
* owner_id references a user
* _A Shop has_one user: this is the person that is running the shop_
* _A Shop has_many products: all of the things that are for sale from a seller/user_