## users
+ GET /api/users - returns users 
+ GET /api/users/:id - get route of specific user 
+ PATCH /api/users/:id - let users update profile information 
+ POST /api/users - signs up new users 

## session
+ POST /api/session - log in user
+ DELETE /api/session - log out user 

## boards
+ GET /api/boards - returns board index
+ GET /api/boards/:id - returns a specific board
+ POST /api/boards - creates a new board 
+ PATCH /api/boards/:id - add a pin to a board 
+ DELETE /api/boards/:id - deletes a board

## pins
+ GET /api/pins - returns pins index 
+ GET /api/pins/:id - returns a specific pin 
+ POST /api/pins - creates a new pin 
+ DELETE /api/pins/:id - deletes a pin (although this should only be a user-created pin)
+ PATCH /api/pins/:id - update information for a specific pin