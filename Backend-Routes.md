# Backend Routes

# HTML

* `GET` `/` StacticPagesController#root -where the backend and frontend connect

# API ENDPOINTS

## Users

* `GET` `/api/users` - returns the user in search feature and all of users corresponding actions on the website
* `POST` `/api/users` - sign up  -creation of user 

## session

* `POST` `/api/session` - logging  or creation of a current session
* `DELETE` `/api/session` -logout or destroying current session

## Products

* `GET` `/api/products` - index for all products
* `GET` `/api/products/:id` -show for a product
* `POST` `/api/products` -creation of a product
* `PATCH` `/api/products/:id` -updating of a product

## Product Discussions (comments)

* `GET` `/api/products_discussion`  - All routes (index of all items)
* `GET` `/api/products_discussion/:id` -Read one comment discussion
* `POST` `/api/products_discussion` -Create a comment
* `PATCH` `/api/products_discussion/:id` -Update a comment
* `DELETE` `/api/products_discussion/:id` -Delete a comment

## Profile

* `GET` `/api/users` -get all users
* `GET` `/api/users/:id` -find one user
* `POST` `/api/users`  -create a user
* `PATCH` `/api/users/:id` -update one user
* `DELETE` `/api/users/:id` -delete one user

## Search ? 

* INDEX /api/searchIndex?:queryString
not really sure how this works would love to talk about it

## Collections