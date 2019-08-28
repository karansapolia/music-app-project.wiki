Database schema designs for the App:

### User model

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