# HTML

- `GET / StaticPagesController#root`

# API Endpoints

## users

- `GET /api/users/:id` - returns details of a single user, their workspace and boards for the user's profile page
- `POST /api/users` - sign up a new user, returns current user information (the new user)
- `PATCH /api/users/:id` - edit a user (only when id is current user)

## session
- `POST /api/session` - log in - returns current user information
- `DELETE api/session` - log out

## boards
- `GET /api/boards/:id` - returns the information for a single board's page, which contains all its lists.
- `POST /api/boards` - creates a new board, return to the new board's show page
- `PATCH /api/boars/:id` - edits a particular board, return to the new board's show page
- `DELETE /api/boards/:id` - deletes a board on the user's show page ( `/api/users/:id` )


## lists
- `POST /api/boards/:board_id/lists` - creates a new list of a board, remain on the board's show page (not sure about this and the PATCH route)
- `PATCH /api/lists/:id` - edits a particular list's title, remain on the board's show page
- `DELETE /api/lists/:id` - deletes a list

Note: Don't need route for `GET /api/lists` or `GET /api/lists/:id` as that information will be part of the `GET /api/boards/:id` request

## cards
- `GET /api/cards/:id - returns the detailed info of a card in a modal view
- `POST /api/cards` - creates a new card with just its title from a list (not sure about this route, should it be nested under board and list?)
- `PATCH /api/cards/:id` - edits a particular card's content
- `DELETE /api/cards/:id` - deletes a card

Note: Don't need route for `GET /api/cards` as that information will be part of the `GET /api/boards/:id` request


## comments
- `GET /api/cards/:card_id/comments` - returns all the comments of a particular card, no need for all comments
- `POST /api/cards/:card_id/comments` - creates a new comment and return info about the comment and the parent card 
- `PATCH /api/comments/:id` - edits a particular comment's content
- `DELETE /api/comments/:id` - deletes a comment

## board_shares
- `GET /api/boards/:board_id/shares` - show all the members of the shared board
- `POST /api/boards/:board_id/shares` - add new member to the shared board
- `DELETE /api/boards/:id/shares/:user_id` -remove a member from the shared board


## card_shares
- `GET /api/cards/:card_id/shares` - show all the members of the shared card
- `POST /api/cards/:card_id/shares` - add new member to the shared card
- `DELETE /api/cards/:card_id/shares/:user_id` -remove a member from the shared board