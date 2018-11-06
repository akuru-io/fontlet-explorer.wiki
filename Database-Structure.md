# Database Structure

## fonts:Schema

```js
    {
      id: String,
      familyName: String,
      description: String,
      license: String,
      designers: [
        {
          name: String,
          gitHubUrl: String
        }
      ],
      version: String,
      foundry: String,
      issueTrackerURL: String,
      srcURL: String,
      coverImageUrl: String,
      fontStyles: [
        {
          styleName: String,
          fontUrl: String
        }
      ],
      tags: [String],
      publishedAt: DateTime,
      updatedAt: DateTime
    }
```