Tentative database schema designs for the App:

### User schema

```js
{
  name: {
    type: String
  },
  email: {
    type: String,
    unique: true
  },
  password: {
    type:String
  },
  userName: {
    type: String,
    unique: true
  },
  profileImage: {
    type: String
  }
}

```

### Song schema
```js
{
  name: {
    type: String
  },
  length: {
    type: number
  },
  artist: {
    type: String
  },
  album: {
    type: String
  },
  coverImage: {
    type: String
  },
  likes: {
    type: Number
  }
}
```

### Playlist schema
```js
{
  name: {
    type: String,
    required: true
  },
  user: {
    type: Schema.Types.ObjectId,
    ref: 'User',
    required: true
  }
  songs: {
    type: [Song],
    required: true
  }
}
```