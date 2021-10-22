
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
        id: 1,
        email: "test2@aA.io",
        name: "Amy",
      },
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",       
      },
      25: {
        id: 25,
        username: "blue_toucan",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           chirpId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```