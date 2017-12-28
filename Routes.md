## Frontend Routes
* `/login`
* `/signup`
* `/games` - all games index
* `/users/:userId` - user's homepage (with gameshelves)
* `/games/:gameId` - game show page with reviews, ratings
* `/gameshelves/:gameshelfId` - gameshelf show page

## API Endpoints
### Users
* `GET /api/users/:id` - user's hompeage
* `POST /api/users` - sign up

### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Games
* `GET /api/games` - returns games feed (index)
* `GET /api/games/:id` - returns a specific game (show)

### Gameshelves
* `GET /api/gameshelves/:id` - returns one gameshelf
* `POST /api/gameshelves` - creates a gameshelf
* `PATCH /api/gameshelves/:id` - edits a gameshelf
* `DELETE /api/gameshelves/:id` - deletes a gameshelf

### Reviews (nested in games)
* `POST /api/games/review` - creates a review
* `PATCH /api/games/review/:id` - edits a review
* `DELETE /api/review/:id` - deletes a review