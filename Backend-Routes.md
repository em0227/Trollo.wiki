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
- `DELETE /api/lists/:id` - deletes a reply

Note: Don't need route for `GET /api/lists` or `GET /api/lists/:id` as that information will be part of the `GET /api/boards/:id` request

## cards

## comments