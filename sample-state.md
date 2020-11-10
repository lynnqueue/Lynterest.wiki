```
{
  entities: {
    pins: {
      1: {
        id: 1,
        body: "imageURL1",
        pinnerId: 11,
        creatorId: 1
      },
      2: {
        id: 2,
        body: "imageURL2",
        pinnerId: 25,
        creatorId: 18
      },
      3: {
        id: 3,
        body: "imageURL3",
        pinnerId: 30,
        creatorId: 6
      }
    },
    boards: {
      7: {
        id: 7,
        pins: [3, 5, 8, 20],
        pinnerId: 29,
      },
      3: {
        id: 3,
        pins: [3, 6, 8, 21],
        pinnerId: 18,
      },
      3: {
        id: 3,
        pins: [20],
        pinnerId: 11,
      }
    }
    users: {
      12: {
        id: 12,
        username: "vanilla_javaaaa",       
      },
      15: {
        id: 15,
        username: "pinpinpin"
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 20 }
}
```