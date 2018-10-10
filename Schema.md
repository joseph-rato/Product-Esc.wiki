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

## Products
| columns        | datatype           | details  |
| ------------- |-------------| ---------|
| `id`      | integer | not null, primary key |
| `maker_id`      | integer | not null, foreign key |
| `product_name`     | string      |  not null  |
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
* `maker_id` references user


## product_discussion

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

* `belongs_to` `:product`  - has one product (belongs to one product discussion)
* `product_id` references product
* `user_id` references `users`
* `body_id` references `product_discussion`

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
* `user_id` references `users`
* `product_id` references `product`

