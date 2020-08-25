This documentation and associated API is a work in progress. You can only access the API if you are already an authenticated user.

![image](https://user-images.githubusercontent.com/226638/91159787-8b9c9880-e696-11ea-85c4-7b1fc0a4bfcf.png)


```graphql
schema {
  query: RootQueryType
}

"""
Categories are the containers for live streaming content.
"""
type Category {
  id: ID

  """
  Name of the category
  """
  name: String

  """
  Parent category, if null this is a parent category
  """
  parent: Category

  """
  Slug of the category
  """
  slug: String

  """
  Parent Name and Name of the category in one string
  """
  tagName: String
}

"""
A channel is a user's actual container for live streaming.
"""
type Channel {
  category: Category
  id: ID

  """
  The language a user can expect in the stream.
  """
  language: String
  status: ChannelStatus
  stream: Stream
  streamKey: String
  thumbnail: String

  """
  The title of the current stream, live or offline.
  """
  title: String
  user: User!
}

enum ChannelStatus {
  LIVE
  OFFLINE
}

"""
The `DateTime` scalar type represents a date and time in the UTC
timezone. The DateTime appears in a JSON response as an ISO8601 formatted
string, including UTC timezone ("Z"). The parsed date and time string will
be converted to UTC if there is an offset.
"""
scalar DateTime

"""
The `Naive DateTime` scalar type represents a naive date and time without
timezone. The DateTime appears in a JSON response as an ISO8601 formatted
string.
"""
scalar NaiveDateTime

type RootQueryType {
  """
  List all categories
  """
  categories: [Category]

  """
  Query individual category
  """
  category(slug: String): Category

  """
  Query individual channel
  """
  channel(username: String): Channel

  """
  List all channels
  """
  channels: [Channel]

  """
  Query individual user
  """
  user(id: Int, username: String): User

  """
  List all users
  """
  users: [User]
}

"""
A stream is a single live stream in, either current or historical.
"""
type Stream {
  avgChatters: Int
  avgViewers: Int
  category: Category!
  channel: Channel!
  countChatters: Int
  countViewers: Int
  endedAt: DateTime
  newSubscribers: Int
  peakChatters: Int
  peakViewers: Int
  resubSubscribers: Int
  startedAt: DateTime!

  """
  The title of the stream.
  """
  title: String
}

"""
A user of Glimesh, can be a streamer, a viewer or both!
"""
type User {
  avatar: String
  confirmedAt: NaiveDateTime

  """
  Exactly the same as the username, but with casing the user prefers
  """
  displayname: String
  id: ID
  profileContentHtml: String
  profileContentMd: String
  socialDiscord: String
  socialInstagram: String
  socialTwitter: String
  socialYoutube: String

  """
  Lowercase user identifier
  """
  username: String
  youtubeIntroUrl: String
}

```