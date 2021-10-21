### 1. Hosting on Heroku (0.5 day)

### 2. Splash/User Auth (2 days)
- Different log-in and log-out landing pages
- Users can sign up for new accounts, sign in to existing accounts, and log out from the current user
- Users can use a demo login with full access to the site rather than creating a new account
- When signing up, users will be asked to provide information to populate their profile (email, password, and name) that can be edited at a later time
- If an invalid input is provided at any point in the sign up or log in process, appropriate error messages will be displayed. These will be cleared on navigating away from the form's page.

note: below features are logged-in users only

### 3. Boards & Navigation Bar (1 days)
- Users can create (can choose different color/theme/title), update and delete boards
- Users can create cards in a board
- Users can access boards/starred cards/notification/user setting in the navigation bar

### 4. List & Cards (Trolls) (2 day)
- Users can create cards with different Trolls shape and color (can customized to have different meaning, such as priority, etc) and update or delete them
- Users can create and delete lists
- Users can drag and drop Troll cards between the lists
- Users can upload attachment on cards

### 5. Sharing Boards (1.5 days)
- Users can share and invite team to edit the cards/lists

### 6. Comments and Due Dates (1.5 day)
- Users can leave comments on a card, new unseen comments will show up as notifications in the navigation bar
- Users can add due date and reminder of a card

### 7. Production README (0.5 day)

## Bonus

### 1. Tags
- Users can add tags to the cards

### 2. Stars
- Shared users can starred a card/list, and can access the starred ones through the navigation bar

### 3. Search
- Users can search for cards with keywords/tags

### 4. Eng/Chi version
- Users can switch between two languages of Trolls

### 5. Auto welcome email and password reset email
- With ActiveMailer

### 6. Data Analytic DashBoard (on finish rate, etc.)
- Users can see analytics on
1. how many cards is set as to-do
2. how many cards is set as finished
3. the above ratio
4. how many cards/lists/boards is added in the recent week
5. the average time to finish a card (maybe based on different tags/priorities)
6. how many cards missed due-date among all finished ones

### 7. Oauth
- Users can choose to log-in with their Google (or other) accounts
