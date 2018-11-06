# Database Structure

## fonts:Schema

```js
    {
      _id: String,
      fintID: String,
      familyName: String,
      description: String,
      license: String,
      fontType: String,
      designers: [
        {
          name: String,
          gitHubURL: String
        }
      ],
      version: String,
      foundry: String,
      issueTrackerURL: String,
      srcURL: String,
      coverImageURL: String,
      fontStyles: [
        {
          styleName: String,
          fontURL: String
        }
      ],
      tags: [String],
      publishedAt: DateTime,
      updatedAt: DateTime
    }
```

## users:Schema

```js
    {
      _id: String,
      firstName: String,
      lastName: String,
      email: String,
      password: String,
      accessToken: String,
      fonts: [String],
      subscriptionType: String,
      subscriptionTokens: [String],
      createdAt: DateTime,
      modifiedAt: DateTime,
      lastSeen: DateTime
    }
```

## subscriptionTokens:Schema

```js
  {
    _id: String,
    token: String,
    fonts: [String],
    users: [String],
    expired: Boolean,
    expireAt: DateTime,
    createdAt: DateTime,
    modifiedAt: DateTime
  }
```