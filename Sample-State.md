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
      }
    },
    photos: {
      1: {
        id: 1,
        title: 'Sun Moon Lake'
        body: 'Beautiful lake in central TaiWan',
        location: 'Nantou County, TaiWan',
        uploaderId: 102,
        imageUrl: http://url.com
      },
      2: {
        id: 2,
        title: 'Lively Shopping District'
        body: 'Best area to shop in Taiwan, can buy many things',
        location: 'Hsi Men Ting, Taipei, TaiWan',
        uploaderId: 102,
        imageUrl: http://url.com
      },
      3: {
        id: 3,
        title: 'Beautiful beach in Okinawa'
        body: 'Water so clear you can see your feet in the sand',
        location: 'Yonehara Beach, Ishigaki City, Okinawa Prefecture, Japan',
        uploaderId: 101,
        imageUrl: http://url.com
      },
      4: {
        id: 4,
        title: 'Castle'
        body: 'Majestic castle in Okinawa',
        location: 'Naha City, Okinawa Prefecture, Japan',
        uploaderId: 101,
        imageUrl: http://url.com
      },
      5: {
        id: 5,
        title: 'Chocolate Hills'
        body: 'Look! It's hills that look like Chocolate!!!',
        location: 'Carmen, Bohol, Philippines',
        uploaderId: 103,
        imageUrl: http://url.com
      },
      6: {
        id: 6,
        title: 'Cruz Daku'
        body: 'Hike up the hill to see this giant cross',
        location: 'Loboc, Bohol, Philippines',
        uploaderId: 103,
        imageUrl: http://url.com
      }
    },
    galleries: {
      1: {
        id: 1,
        title: 'TaiWan Trip'
        creatorId: 102
      },
      2: {
        id: 2,
        title: 'Okinawa Travel'
        creatorId: 101
      },
      3: {
        id: 3,
        title: 'Better in the Philippines'
        creatorId: 103
      }
    }
  },
  picturesToGalleries: {
    1: {
      id: 1,
      photoId: 1,
      galleryId: 1
    },
    2: {
      id: 2,
      photoId: 2,
      galleryId: 1      
    },
    3: {
      id: 3,
      photoId: 3,
      galleryId: 2
    },
    4: {
      id: 4,
      photoId: 4,
      galleryId: 2
    },
    5: {
      id: 5,
      photoId: 5,
      galleryId: 3
    },
    6: {
      id: 6,
      photoId: 6,
      galleryId: 3
    }
  },
  follows: {
    1: {
      id: 1,
      followerId: 101,
      followeeId: 102
    },
    2: {
      id: 2,
      followerId: 102,
      followeeId: 101
    },
    3: {
      id: 3,
      followerId: 103,
      followeeId: 101
    },
    4: {
      id: 4,
      followerId: 103,
      followeeId: 102
    }
  },
  likes: {
    1: {
      id: 1,
      likerId: 102,
      pictureId: 3
    },
    2: {
      id: 2,
      likerId: 102,
      pictureId: 4
    },
    3: {
      id: 3,
      likerId: 101,
      pictureId: 2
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