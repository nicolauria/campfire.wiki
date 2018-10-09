```js
{
  entities: {
    channels: {
      1: {
        id: 1,
        name: "app-academy",
        private: true,
        description: "this is the channel for App Academy!",
        direct_message: true
      },
    },
    messages: {
      1: {
        id: 1,
        body: "this is a sample message",
        user_id: 1
      }
    },
    subscriptions: {
      1: {
        id: 1,
        user_id: 1,
        channel_id: 1
      },
    },
    users: {
      11: {
        id: 11,
        username: "william103",
        email: "william@gmail.com"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    slackForm: ["Form body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```