### 1. Hosting on Heroku (0.5 day)

### 2. Splash/User Auth (2 days)
- Different log-in and log-out landing pages
- Users can sign up for new accounts, sign in to existing accounts, and log out from the current user
- Users can use a demo login with full access to the site rather than creating a new account
- When signing up, users will be asked to provide information to populate their profile (email, password, and name) that can be edited at a later time
- If an invalid input is provided at any point in the sign up or log in process, appropriate error messages will be displayed. These will be cleared on navigating away from the form's page.

note: below features are logged-in users only

### 3. Boards & Navigation Bar (1 days)
- User by default have 1 private workspace (could add more workspace and change settings in future bonus)
- Users can create (can choose different color/theme/title), update and delete boards
- Users can create cards in a board
- Users can access boards/notification/user setting in the navigation bar (could add starred boards & search function in the future)

### 4. List & Cards Part1 (Trolls) (2 day)
- Users can create cards, and update or delete them
- Users can create and delete lists (List are shape like Trolls, and when cards are added, cards will stack in the Troll's hair and its hair will grow longer as more cards added in)
- Users can edit descriptions/tasks in the card, and do basic styling like strikethrough, etc. Using quill.js for this.
- Card can be marked as 'Done' 

### 4.5 List & Cards Part2 (1 day) 
- Users can drag and drop cards between the lists 
- Users can upload attachment on cards

### 5. Sharing Boards and Inviting Teamwork (1.5 days)
- Users can share and invite team members to edit and create cards/lists (but invited members can not delete the board, and users who are not the creator of cards/lists can not delete the cards/lists either.)

### 6. Comments and Due Dates (1.5 day)
- Users can leave comments on a card
- Users can add due date
- Cards that are overdue will be marked 'OVERDUE' in red

### 7. Production README (0.5 day)

## Bonus

### 1. Notification & Reminder
- Users can receive notifications and reminder when:
   - Users related to a card get notification when the card is moved
   - Users related to a card get notification when the card is mark 'done' (and a happy Troll gif)
   - new unseen comments will show up as notifications in the navigation bar
   - reminder when it's 1 day before the due day of a card
   - Users related to a will receive OVERDUE notification (and a sad Troll gif)
- Notifications icon will be at the nav bar, displaying a number indicating how many unread(unclicked) notifications
- When click on the icon, will show a drop-down of notifications (up to 5 notifications, and 1 block saying 'See More')
- When click on a notification, users will be redirect to the particular card/comment
- After user clicks on the card, the notification icon number will decrease
- When click on the 'See More' option in the drop-down, will redirect to the notification index page showing all notifications. Unread ones will be highlighted, index page will only display the notifications in 7 days, any notifications older than 7 days will be removed from page and deleted in DB.

### 2. Tags & Labels
- Users can add tags to the cards
- Users can sort/filter the cards by tags

### 3. Stars
- Shared users can starred a card/list, and can access the starred ones through the navigation bar

### 4. Search
- Users can search for cards with keywords/tags

### 5. Eng/Chi version
- Users can switch between two languages of Trolls

### 6. Mention
- Users can mention another user (and that user will get notification) in a card/comment

### 7. Refactor Notification using WebSocket to achieve real-time notifications

### 8. Auto welcome email and password reset email
- With ActiveMailer

### 9. Data Analytic DashBoard (on finish rate, etc.)
- Users can see analytics on
1. how many cards is set as to-do
2. how many cards is set as finished
3. the above ratio
4. how many cards/lists/boards is added in the recent week
5. the average time to finish a card (maybe based on different tags/priorities)
6. how many cards missed due-date among all finished ones

### 10. Oauth
- Users can choose to log-in with their Google (or other) accounts
