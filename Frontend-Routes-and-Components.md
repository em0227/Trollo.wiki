## Organization for Frontend Components:
- `Root`
   - `App`
      - [ `Main Component` ]

The following routes will be defined in the App Component, and will render the components as the [Main Component] above. 

## If not logged in:
- `/`
  - `SplashContent`
- `/login`
  - `LoginForm`

Note: signup and login can share the same session form

## If logged in:
- `/users/:userId/boards
  - `Header`
    - `NavLinks`
    - `UserInfo`
  - `BoardsIndex`

- `/boards/:boardTitle
  - `BoardHeader`
  - `Lists`
    -`Cards`

- `/cards/:cardTitle (modal view)

- 


## Modals
- card info page (can view and edit)