```js
{
  entities: {
    users: {
      101: {
        id: 101,
        username: 'bobby555',
        email: 'bobby@aa.io',
        profilePhoto: http://url.com
      },
      102: {
        id: 102,
        username: 'jenny95611',
        email: 'jennyf@aa.io',
        profilePhoto: http://url.com
      },
      103: {
        id: 103,
        username: 'rick901',
        email: 'rick9@aa.io',
        profilePhoto: http://url.com
      },
    },
    photos: {
      1: {
        id: 1,
        title: 'Sun Moon Lake'
        body: 'Beautiful lake in central TaiWan',
        location: 'Nantou County, TaiWan',
        uploaderId: 102,
        galleryId: 1
      },
    },
    galleries: {
      1: {
        id: 1,
        title: 'TaiWan Trip'
        creatorId: 102
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    session: ["Incorrect username or password", "Username has already been taken", "Password is too short (minimum is 6 characters)"]
    photos: ["Title can't be blank"]
    galleries: ["Title can't be blank"]
  },
  session: { currentUserId: 101 }
}
```