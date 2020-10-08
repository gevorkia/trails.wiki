# HTML
* `GET/` StaticPagesController#root

# API Endpoints
## users
* `GET /api/users` - returns user information to be displayed on profile 
* `POST /api/users` - sign up
* `PATCH /api/user/:id` - edit user profile

## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## trails
* `GET /api/trails` - returns trails associated with a specific park (?)
* `GET /api/trails/:id` - returns information for a specified trail 

## parks 
* `GET /api/parks/:id` - returns information for specified park

## reviews 
* `GET /api/reviews` - returns reviews
* `GET /api/reviews/:id` - returns a review (or always editing from a list?)
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review

## photos
* `GET /api/photos` - returns photos
* `POST /api/photos` - create a photo (upload)
* `DELETE /api/reviews/:id` - delete a photo

Bonus: favorited hikes?