## State Shape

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
    },
    routes: {
      1: {
        id: 1,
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
    comments: {
      1: {
        id: 1,
        body: "The road on this route is smooth and wonderful!",
        routeId: 3,
        authorId: 2,
      },
      2: {
        id: 2,
        body: "Great, mellow downhill cruise!",
        routeId: 3,
        authorId: 1,
      },
      3: {
        id: 3,
        body: "I tried this route and loved it, thanks for sharing!",
        routeId: 1,
        authorId: 2,
      }
    },
    friends: {
      1: {
        id: 1,
        UserId1: 3,
        UserId2: 2,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    signUp: ["Username has already been taken", "Password is less than 6 characters"],
    login: ["Invalid username and/or password"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```
