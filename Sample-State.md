```js
{
  entities: {
    users: {
      1: {
        username: 'Bob',
        email: 'bob@gmail.com'
      }
    },
    albums: {
      1: {
        id: 1,
        name: 'figurines',
        description: 'completed figurines',
        userId: 1
      },
      2: {
        id: 2,
        name: 'plants',
        description: 'monthly photos of my bonsai',
        userId: 1
      }
    },
    photos: {
      1: {
        id: 1,
        description: 'Gundam Build ---',
        albumId: 1,
        userId: 1
      },
      2: {
        id: 2,
        description: 'day 300 with my ficus microcarpa ginseng',
        albumId: 2,
        userId: 1
      }
    }
  },
  ui: {
    loading: true/false, // images loading on the bottom
    modal: true/false // login / signup modal
  },
  errors: {
    login: ['Incorrect username or password'],
    albumForm: ['Album name cannot be blank'],
    imageForm: ['Photo name cannot be blank']
  },
  session: {
    currentUserId: 1
  }
}
```