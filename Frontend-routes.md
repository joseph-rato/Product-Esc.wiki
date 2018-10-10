# Frontend Routes

Our Components are Organized as follows: 

* `Root`
  * `App`
    * `navBar`
    * (EVERYTHING ELSE)
    * `Footer`

These will render between Nav and Footer

* `/`
  * `productIndex`
* `/product`
    * `productReview`
    * `productIndexItem`
      * `productDiscussion`
        * `productDiscussionComment`
* `/login`
  * `sessionForm`
* `/signup`
  * `sessionForm`
* `/user/:userId`
  * Header with profile info
// each of these will take over rest of the page when navigated 
//   to 
  * (./ = /user/:userId)
    * `likeIndex` add `./upvotes` 
    * `collectionIndex` `./collections` 
    * `tagIndex` `./tags` 
    * `followsIndex` `./follows`  




