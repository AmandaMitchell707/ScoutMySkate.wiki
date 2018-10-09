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
        mapCenter: [37.4938, 20.9385],
        zoom: 6,
        description: "This skate starts downtown and ends up by the river.",
        completion_time: '0:30:00',
        authorId: 1,
      },
      2: {
        id: 2,
        mapCenter: [108.6154, 130.4611],
        zoom: 8,
        description: "This skate takes you by several SF skate parks.",
        completion_time: '2:30:00',
        authorId: 1,
      },
      3: {
        id: 3,
        mapCenter: [18.6115, 164.8865],
        zoom: 11,
        description: "This is my favorite skate through the creek path in Burlingame.",
        completion_time: '1:30:00',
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
        friender_id: 2,
        friendee_id: 1,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    signUp: ["Username is already in use", "Password must be at least 6 characters"],
    login: ["Invalid username and/or password"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```
