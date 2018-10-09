## Users

| columns        | details           | data type  |
| ------------- |:-------------:| -----:|
| `id`      | not null, primary key| integer |
| `email`      | not null      |   string |
| `username` | not null      |    string |
| `website` | not null      |    string |
| `session_token` | not null      |    string |
| `created_at` | not null      |    datetime |
| `updated_at` | not null      |    datetime |

* add index on `username unique: true`
* add index on `email unique: true`
* `has_many` `:products` - can have many products released
* `has_many` `:reviews` - can have many reviews written
* `has_many` `:follows` - can have many follows (this table has not been written yet will do if extra time)
* `has_many` `:likes` - can have many likes (this table has not been written yet will do if extra time)
* `has_many` `:comments` - essentially the product_discussion section of a review

## Products
| columns        | details           | datatype  |
| ------------- |:-------------:| -----:|
| `id`      | not null, primary key | integer|
| `maker`      | not null, foreign key | integer|
| `product name`     | not null      |  string  |
| `website`     | not null      |  string  |
| `social` |       |    string |
| `photos`     | not null      |  string  |
| `video`     | not null      |  string  |
| `description`     | not null      |  string  |
| `around_the_web`     | not null      |  string  |
| `created_at` | not null      |    datetime |
| `updated_at` | not null      |    datetime |

* add index `maker` -foreign key to user
* add index `product name unique: true` -uniquely named products
* `belongs_to` `:maker` -one founder/poster
* `has_many` `:reviews` - can have many reviews of its product
* `has_many` `:comments` - one product discussion section but many comments within it

## Product Discussion

| columns        | details           | datatype  |
| ------------- |:-------------:| -----:|
| `id`      | not null, primary key | integer|
| `user_id`      | not null, foreign key | integer|
| `product_id`     | not null, foreign key      |  integer  |
| `comment`     |    not null   |    string |
| `comment_id`     |    foreign key  |  integer  |
| `created_at` | not null      |    datetime |
| `updated_at` | not null      |    datetime |

* add `index user_id` -foreign key to a user who made the "comment"
* add `product_id` -foreign key to a product
* add `comment_id` -foreign key to another comment if it's a comment responding to another comment
* `has_many` `:responses` -has many responses sometimes
* `belongs_to` `:product`  - has one product (belongs to one product discussion)
* `belongs_to` `:user`  - has one author

## Reviews

| columns        | details           | datatype  |
| ------------- |:-------------:| -----:|
| `id`      | not null, primary key | integer|
| `rating`      | not null | integer|
| `comment`     | not null      |  string  |
| `pro` |       |    string |
| `con`    |      |  string  |
| `product_id`    |   not null, foreign key  |  integer  |
| `user_id`    |   not null, foreign key  |  integer  |
| `time_used`    |    foreign key  |  integer  |
| `created_at` | not null      |    datetime |
| `updated_at` | not null      |    datetime |

* add `index product_id`
* add `user_id`
* `belongs_to` `:user` - has one author
* `belongs_to` `:product` - is reviewing one product
