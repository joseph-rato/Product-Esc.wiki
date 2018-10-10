## `Users`

| columns        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `email`      | string      |  not null, unique  |
| `username` | string     |    not null, unique  |
| `website` | string      |    not null  |
| `password_digest` | string      |    not null, indexed |
| `session_token` | string      |    not null, unique |
| `created_at` | datetime      |    datetime |
| `updated_at` | datetime      |    datetime |

* add index on `username, unique: true`
* add index on `email, unique: true`
* add index on `session_token unique: true`

## `Products`
| columns        | datatype           | details  |
| ------------- |-------------| ---------|
| `id`      | integer | not null, primary key |
| `maker_id`      | integer | not null, foreign key, indexed |
| `product_name`     | string      |  not null, unique  |
| `website`     |    string   |  not null  |
| `social` |    string   |    |
| `photos`     | string      |  not null  |
| `video`     | string      |   |
| `description`     | string      |  not null  |
| `around_the_web`     | string      |    |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

* add index `product name unique: true` 
* `maker_id` references user


## `Product_Discussion`

| columns       | datatype     | details   |
| ------------- |--------------| -----------|
| `id`          | integer      | not null, primary key|
| `user_id`      | integer | not null, foreign key, indexed|
| `product_id`     | integer      |  not null, foreign key, indexed  |
| `body`     |    string   |    not null |
| `body_id`     |    integer  |  foreign key, indexed  |
| `created_at` |  datetime     |    not null |
| `updated_at` | datetime     |    not null |

* `product_id` references `product`
* `user_id` references `users`
* `body_id` references `product_discussion`

## `Reviews`

| columns        | data type     | details                 |
| -------------- |-----------  | -------------------------|
| `id`           | integer     |  not null, primary key   |
| `rating`       |  not null   | integer                  |
| `comment`      |  string     |  not null                |
| `pro`          |    string   |                          |
| `con`          |  string     |                          |
| `product_id`   |  integer    |   not null, foreign key, indexed  |
| `user_id`      |  integer    |   not null, foreign key, indexed  |
| `time_used`    |  string    |              |
| `created_at`   |    datetime | not null                 |
| `updated_at`   |    datetime | not null                 |


* `user_id` references `users`
* `product_id` references `product`

