# Backend Routes

# HTML

* `GET` `/` StacticPagesController#root

# API ENDPOINTS

## Users

* `GET` `/api/users` - returns the user in search feature and all of users corresponding actions on the website
* `POST` `/api/users` - sign up

## session

* `POST` `/api/session`
* `DELETE` `/api/session`

## Products

* `GET` `/api/products`
* `GET` `/api/products/:id`
* `POST` `/api/products`
* `PATCH` `/api/products/:id`

## Product Discussions

* `GET` `/api/productDiscussion`
* `GET` `/api/productsDiscussion/:id`
* `POST` `/api/productsDiscussion`
* `PATCH` `/api/productsDiscussion/:id`
* `DELETE` `/api/productsDiscussion/:id`

## Profile

* `GET` `/api/users`
* `GET` `/api/users/:id`
* `POST` `/api/users`
* `PATCH` `/api/users/:id`
* `DELETE` `/api/users/:id`

## Search ? 

* INDEX /api/searchIndex?:queryString
not really sure how this works would love to talk about it

## Collections