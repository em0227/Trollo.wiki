## Organization for Frontend Components:
- `Root`
   - `App`
      - [ `Main Component` ]
      - `Footer`

The following routes will be defined in the App Component, and will render the components as the [Main Component] above. 

## If not logged in:
- `/`
  - `SplashContent`
- `/login`
  - `LoginForm`
- `/signup`
  - `signupForm`

Note: signup and login can share the same session form

## If logged in:
- `/users/:userId/boards`
  - `Header`
    - `NavLinks`
    - `UserInfo`
  - `BoardsIndex`


- `users/:userId/records`
  - `Boards`
  - `Cards`
  - `Activity` (maybe)

- `/boards/:boardTitle`
  - `BoardHeader`
  - `ListsIndex`
    - `CardsIndex`


## Modals
- card info page (can view and edit (with a toolbar on left), will show all the comments related to the card)