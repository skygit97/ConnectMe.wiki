``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "skumtong@gmail.com",
        first_name: "Sky",
        last_name: "Kumtong",
        birthday: "1997-04-18",
        gender: "Male"
      },
      2: {
        id: 2,
        email: "demo_email@gmail.com",
        first_name: "Demo",
        last_name: "User",
        birthday: "2000-01-01",
        gender: "Other"
      }
    },
    posts: {
      1: {
        id: 1,
        authorId: 1,
        content: "Try ConnectMe!",      
      }
    },
    comments: {
      1: {
        id: 1,
        authorId: 2,
        content: "I totally agree. Try ConnectMe!",      
      }
    }
  },
  session: {
    id: 1
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["The email and/or password combination isn't connected to an account. Please try again."],
    signup: ["Please enter your first name."],
  }
}
```