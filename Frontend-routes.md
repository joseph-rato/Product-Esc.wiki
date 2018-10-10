# Frontend Routes

Our Components are Organized as follows: 

* `Root`
  * `App`
    * `NavBar`
    * (EVERYTHING ELSE)
    * `Footer`

These will render between Nav and Footer

* `/`
  * `ProductIndex`
* `/Product`
    * `ProductReview`
    * `ProductIndexItem`
      * `ProductDiscussion`
        * `ProductDiscussionComment`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/user/:userId`
  * Header with profile info
// each of these will take over rest of the page when navigated to 
  * (`./` = `/user/:userId`)
    * `LikeIndex` add `./upvotes` 
    * `CollectionIndex` `./collections` 
    * `TagIndex` `./tags` 
    * `FollowsIndex` `./follows`  




