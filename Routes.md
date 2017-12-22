## Frontend Routes
* `/login`
* `/signup`
* `/games` - games index
* `/games/:userId/gameshelves` - user's gameshelves
* `/games/:gameId` - game show page with reviews, ratings

## API Endpoints
### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Games
* `GET /api/games` - returns games feed
* `GET /api/games/:gameid` - returns a specific game's page

### Gameshelves
* `GET /api/gameshelves/:id` - returns a gameshelf's page
* `POST /api/gameshelves` - creates a gameshelf
* `PATCH /api/gameshelves/:id` - edits a gameshelf
* `DELETE /api/gameshelves/:id` - deletes a gameshelf

### Reviews
* `POST /api/games/review` - creates a review
* `PATCH /api/games/review/:id` - edits a review
* `DELETE /api/games/review/:id` - deletes a review