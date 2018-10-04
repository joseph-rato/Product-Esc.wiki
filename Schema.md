## Users

| columns        | details           | data type  |
| ------------- |:-------------:| -----:|
| id      | not null, primary key| integer |
| email      | not null      |   string |
| username | not null      |    string |
| website | not null      |    string |
| session_token | not null      |    string |
| created_at | not null      |    integer |
| updated_at | not null      |    integer |

add index on id 
add index on username

## Products
| columns        | details           | datatype  |
| ------------- |:-------------:| -----:|
| id      | not null, primary key | integer|
| maker      | not null, foreign key | integer|
| product name     | not null      |  string  |
| website     | not null      |  string  |
| social |       |    string |
| photos     | not null      |  string  |
| video     | not null      |  string  |
| description     | not null      |  string  |
| around the web     | not null      |  string  |

add index id
add index product name


## Product Discussion

| columns        | details           | datatype  |
| ------------- |:-------------:| -----:|
| id      | not null, primary key | integer|
| user_id      | not null, foreign key | integer|
| product_id     | not null, foreign key      |  integer  |
| comment     |    not null   |    string |
| comment_id     |    foreign key  |  integer  |

add index user_id, product_id, id, comment_id

## Reviews

| columns        | details           | datatype  |
| ------------- |:-------------:| -----:|
| id      | not null, primary key | integer|
| rating      | not null | integer|
| comment     | not null      |  string  |
| pro |       |    string |
| con    |      |  string  |
| product_id    |   not null, foreign key  |  integer  |
| user_id    |   not null, foreign key  |  integer  |
| time used    |    foreign key  |  integer  |

add index product_id, user_id, id


