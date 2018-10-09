# My MVP List
### Product Escape 
This is a website where founders can share first looks at their new products that are coming out. Users can rate and share products that they like and keep track of any developments related to products they're interested in.

## 1. **Hosting on Heroku** 
### _day 1: 09/10/2018_


## 2. **Production README**
### _day 1: 09/10/2018_


## 3. **New account creation, login, and guest/demo login** 
### _days 2-3: 10/10/2018 - 11/10/2018_
* Users can sign up, sign in, log out
* Users can use a demo login to try the site
* Users can't use certain features without logging in (commenting liking & following)


## 4. **Products** 
### _days 4-5: 12/10/2018 - 13/10/2018_
* logged in users can become a maker(post products)
* can connect to linked websites
* can watch videos/click through images
* can read description
* can look at articles related to product
* maybe this has a has many review relationship (not sure if review would be part of the product)


## 5. **Profile Page** 
### _days 6: 14/10/2018_
* header (username/headline/tag/etc)
* have nav bar to available abilities for profile (likes/things followed/collections made/followers/following) shows index of these things
* basically aggregate of all link tables and user info


## 6. **Product Discussion** 
### _days 7-8: 15/10/2018 - 16/10/2018_
* has the full cycle of CRUD 
   * Create - can create a new comment saving it to the database (to make it persist)
   * Read - can read other comments from database on the related Product's show page (read persisted comments)
   * Update - can update comments on related Product's show page then save it to database (to have it persist)
   * Delete - can delete comments on related Product's show page and from database
* included at end of products
* comment section responding to other comments
* list of users involved 
* able to reply update share direct message
* each comment shows username @tag and job/maker title


## 7. **Search (Users or Products)** 
### _days 9: 17/10/2018_
* able to search for username @tag or product name
* search only by inputted letters 
* drop down auto fill 
* index results by people or products and sort by upvotes 
* filter by time release, alive/dead
* potentially give filters by tags (extra)


## 8. **CSS Styling** 
### _days 9-10: 18/10/2018 - 19/10/2018_
* additional changes to css not already made to make it look pixel perfect 
* correctly adding seed data so products and users look fully fleshed out


## 9. Bonus: Collections (if ahead of schedule)
* add tables that people can add to of their own accord
* create these tables allow naming and size to vary, easy click to add
* allow for easy like and follow and dropdown show for specific product and connection to page and access to comment section


## 10. Bonus: Upvotes and Tags (if ahead of schedule)
* allow anything to be upvoted
* give products a tag 
* sort by tags
* search by tags