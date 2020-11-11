# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* POST /api/users - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out

### pins
* GET /api/pins - returns relevant pins (filtered by data / params)
* GET /api/pins/:id - returns a pin
* POST /api/pins - create a pin
* DELETE /api/pins/:id - remove a pin

### boards
* GET /api/boards - returns relevant boards (filtered by data / params)
* GET /api/boards/:id - returns a board
* POST /api/boards - create a board
* PATCH /api/boards/:id - edit a board
* DELETE /api/boards/:id - remove a board