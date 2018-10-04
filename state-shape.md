
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "metal_monk",
        email: "me@gmail.com",
      },
      2: {
        id: 2,
        username: "bonnie_thunders",
        email: "skater@girl.com",
      }
    }
    routes: {
      1: {
        id: 2,
        map: image1.jpg,
        authorId: 1,
      },
      2: {
        id: 2,
        map: image2.jpg,
        authorId: 1,
      },
      3: {
        id: 3,
        map: image3.jpg,
        authorId: 2,
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username and/or password"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```
