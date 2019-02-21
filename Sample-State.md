```js
{
  entities: {
    chirps: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        authorId: 11,
        likerIds: [11, 25]
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        authorId: 25,
        likerIds: []
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```