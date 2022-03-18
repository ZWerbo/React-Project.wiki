### users 
 - POST api/users -signup new user
 - GET api/users/:id -private page for user
 - PATCH api/user/:id -user can edit profile 
 - GET api/users/:id/favorites -user can pull up favorite restaurant(s)
 - GET api/users/:id/reservations - user can check their reservations

### session 
 - POST api/session -login the user
 - DELETE api/session -logout the user bring back to homepage

### restaurants 
 - GET /api/restaurants/:id - single restaurant page with information(all pertinent like menu, reviews, ect)
 - Get /api/restaurants/search - custom route in order to search restaurants 

### reviews 
 - POST /api/restaurants/:rest_id/reviews -Allows user to write a review
 - PATCH /api/reviews/:review_id -User can edit review
 - DELETE /api/reviews/:reivew_id - User can delete review

### favorites 
 - POST /api/restaurants/restaurant_id/favorites -User can add restaurant to favorites 
 - DELETE /api/restaurants/:restaurant_id/favorites/:id -user can take restaurant off favorite

### reservations 
  - POST /api/restaurants/:rest_id/reservations -Make a reservation at restaurant 
  - DELETE /api/restaurants/:rest_id/reservations/reserve_id -delete the reservation 







