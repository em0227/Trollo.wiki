
```
{
  entities: {

    users: {
      1: {
        id: 1,
        email: "test@aA.io",
        name: "Emily",
      },
      2: {
        id: 2,
        email: "test2@aA.io",
        name: "Amy",
      },
    },

    boards: {
      2: {
        id: 2,
        title: "live-sprint-10-18",
        author_id: 1,
        bg_color: 'orange',
        sharedCoworkerIds: [2]
      },
      2: {
        id: 1,
        title "done-sprint-10-1",
        author_id: 1,
        bg_color: 'yellow',
        sharedCoworkerIds: [2]
      }
    },

    lists: {
        1: {
           id: 1, 
           title: "to-do",
           board_id: 2,
           author_id: 1,
           createdAt: "2021-10-10T15:13:50.170Z"
        }
    },

    cards: {
        1: {
           id: 1, 
           title: "set up Heroku",
           description: "starting a new app, need to set up Heroku backend by 10/15",
           list_id: 1,
           author_id: 1,
           createdAt: "2021-10-11T15:13:50.170Z",
           done: true,
           commentsIds: [1],
           sharedCoworkerIds: [2]
        }
    },

    comments: {
        1: {
           id: 1, 
           body: "finished early on 10/13",
           author_id: 2,
           parentCard_id: 1,
           createdAt: "2021-10-13T15:13:50.170Z"
        }
    },

    ui: {
      loading: true/false,
       modal: true/false
    },

    errors: {
      login: ["Incorrect username/password combination"],
      cardForm: ["Card title cannot be blank"],
    },

    session: { currentUserId: 25 }
 }
```