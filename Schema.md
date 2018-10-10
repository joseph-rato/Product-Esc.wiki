## Users

| columns        | details           | data type  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `email`      | string      |  not null  |
| `username` | string     |    not null  |
| `website` | string      |    not null  |
| `session_token` | string      |    not null |
| `created_at` | datetime      |    datetime |
| `updated_at` | datetime      |    datetime |

* add index on `username unique: true`
* add index on `email unique: true`
* `has_many` `:products` - can have many products released
* `has_many` `:reviews` - can have many reviews written
* `has_many` `:follows` - can have many follows (this table has not been written yet will do if extra time)
* `has_many` `:likes` - can have many likes (this table has not been written yet will do if extra time)
* `has_many` `:comments` - essentially the product_discussion section of a review

## Products
| columns        | datatype           | details  |
| ------------- |-------------| ---------|
| `id`      | integer | not null, primary key |
| `maker`      | integer | not null, foreign key |
| `product name`     | string      |  not null  |
| `website`     |    string   |  not null  |
| `social` |    string   |    |
| `photos`     | string      |  not null  |
| `video`     | string      |   |
| `description`     | string      |  not null  |
| `around_the_web`     | string      |    |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

* add index `maker` -foreign key to user
* add index `product name unique: true` -uniquely named products
* `belongs_to` `:maker` -one founder/poster
* `has_many` `:reviews` - can have many reviews of its product
* `has_many` `:comments` - one product discussion section but many comments within it

## Product Discussion

| columns       | datatype     | datatype   |
| ------------- |--------------| -----------|
| `id`          | integer      | not null, primary key|
| `user_id`      | integer | not null, foreign key|
| `product_id`     | integer      |  not null, foreign key  |
| `body`     |    string   |    not null |
| `body_id`     |    integer  |  foreign key  |
| `created_at` |  datetime     |    not null |
| `updated_at` | datetime     |    not null |

* add `index user_id` -foreign key to a user who made the "comment"
* add `product_id` -foreign key to a product
* add `comment_id` -foreign key to another comment if it's a comment responding to another comment
* `has_many` `:responses` -has many responses sometimes
* `belongs_to` `:product`  - has one product (belongs to one product discussion)
* `belongs_to` `:user`  - has one author
* `belongs_to` `:productDiscussion` - can belong to a comment if it's not the first comment
* `has_many` `:productDiscussions` - has many comments if there are many of them

## Reviews

| columns        | details     | datatype                 |
| -------------- |-----------  | -------------------------|
| `id`           | integer     |  not null, primary key   |
| `rating`       |  not null   | integer                  |
| `comment`      |  string     |  not null                |
| `pro`          |    string   |                          |
| `con`          |  string     |                          |
| `product_id`   |  integer    |   not null, foreign key  |
| `user_id`      |  integer    |   not null, foreign key  |
| `time_used`    |  integer    |    foreign key           |
| `created_at`   |    datetime | not null                 |
| `updated_at`   |    datetime | not null                 |

* add `index product_id`
* add `user_id`
* `belongs_to` `:user` - has one author
* `belongs_to` `:product` - is reviewing one product
