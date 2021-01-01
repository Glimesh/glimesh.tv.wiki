This documentation and associated API is a work in progress. 

**API URL**: https://glimesh.tv/api

**API GraphQL Websocket URL**: wss://glimesh.tv/api/socket?token={oauth_token}

**OAuth Applications**: https://glimesh.tv/users/settings/applications

You can access the API via your authenticated user, or via an OAuth Access Token. 

![image](https://user-images.githubusercontent.com/226638/93077763-4c3ee780-f657-11ea-9c64-66bbdbf6bc08.png)


```graphql
schema {
  query: RootQueryType
  mutation: RootMutationType
  subscription: RootSubscriptionType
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
  chatMessages: [ChatMessage]
  chatRulesHtml: String
  chatRulesMd: String
  id: ID
  inaccessible: Boolean
  insertedAt: NaiveDateTime!

  """
  The language a user can expect in the stream.
  """
  language: String
  status: ChannelStatus
  stream: Stream
  streamKey: String
  streamer: User!
  thumbnail: String

  """
  The title of the current stream, live or offline.
  """
  title: String
  updatedAt: NaiveDateTime!
  user: User! @deprecated(reason: "Please use the streamer field")
}

enum ChannelStatus {
  LIVE
  OFFLINE
}

"""
A chat message sent to a channel by a user.
"""
type ChatMessage {
  channel: Channel!
  id: ID
  insertedAt: NaiveDateTime!

  """
  The chat message.
  """
  message: String
  updatedAt: NaiveDateTime!
  user: User!
}

input ChatMessageInput {
  message: String
}

"""
The `DateTime` scalar type represents a date and time in the UTC
timezone. The DateTime appears in a JSON response as an ISO8601 formatted
string, including UTC timezone ("Z"). The parsed date and time string will
be converted to UTC if there is an offset.
"""
scalar DateTime

"""
A follower is a user who subscribes to notifications for a particular channel.
"""
type Follower {
  hasLiveNotifications: Boolean
  id: ID
  insertedAt: NaiveDateTime!
  streamer: User!
  updatedAt: NaiveDateTime!
  user: User!
}

"""
The `Naive DateTime` scalar type represents a naive date and time without
timezone. The DateTime appears in a JSON response as an ISO8601 formatted
string.
"""
scalar NaiveDateTime

type RootMutationType {
  """
  Create a chat message
  """
  createChatMessage(channelId: ID!, message: ChatMessageInput!): ChatMessage

  """
  End a stream
  """
  endStream(streamId: ID!): Stream

  """
  Update a stream's metadata
  """
  logStreamMetadata(metadata: StreamMetadataInput!, streamId: ID!): Stream

  """
  Start a stream
  """
  startStream(channelId: ID!): Stream

  """
  Update a stream's thumbnail
  """
  uploadStreamThumbnail(streamId: ID!, thumbnail: Upload!): Stream
}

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
  channel(id: ID, streamKey: String, username: String): Channel

  """
  List all channels
  """
  channels: [Channel]

  """
  List all follows or followers
  """
  followers(streamerUsername: String, userUsername: String): [Follower]

  """
  Get yourself
  """
  myself: User

  """
  List all subscribers or subscribees
  """
  subscriptions(streamerUsername: String, userUsername: String): [Sub]

  """
  Query individual user
  """
  user(id: Int, username: String): User

  """
  List all users
  """
  users: [User]
}

type RootSubscriptionType {
  channel(id: ID): Channel
  chatMessage(channelId: ID): ChatMessage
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
  endedAt: NaiveDateTime
  id: ID
  insertedAt: NaiveDateTime!
  metadata: [StreamMetadata]
  newSubscribers: Int
  peakChatters: Int
  peakViewers: Int
  resubSubscribers: Int
  startedAt: NaiveDateTime!
  thumbnail: String

  """
  The title of the stream.
  """
  title: String
  updatedAt: NaiveDateTime!
}

"""
A single instance of stream metadata.
"""
type StreamMetadata {
  audioCodec: String
  id: ID
  ingestServer: String
  ingestViewers: String
  insertedAt: NaiveDateTime!
  lostPackets: Int
  nackPackets: Int
  recvPackets: Int
  sourceBitrate: Int
  sourcePing: Int
  stream: Stream!
  streamTimeSeconds: Int
  updatedAt: NaiveDateTime!
  vendorName: String
  vendorVersion: String
  videoCodec: String
  videoHeight: Int
  videoWidth: Int
}

input StreamMetadataInput {
  audioCodec: String
  ingestServer: String
  ingestViewers: Int
  lostPackets: Int
  nackPackets: Int
  recvPackets: Int
  sourceBitrate: Int
  sourcePing: Int
  streamTimeSeconds: Int
  vendorName: String
  vendorVersion: String
  videoCodec: String
  videoHeight: Int
  videoWidth: Int
}

"""
A subscription is an exchange of money for support.
"""
type Sub {
  endedAt: DateTime
  id: ID
  insertedAt: NaiveDateTime!
  isActive: Boolean
  price: Int
  productName: String
  startedAt: DateTime!
  streamer: User!
  updatedAt: NaiveDateTime!
  user: User!
}

"""
Represents an uploaded file.
"""
scalar Upload

"""
A user of Glimesh, can be a streamer, a viewer or both!
"""
type User {
  avatar: String
  avatarUrl: String
  confirmedAt: NaiveDateTime

  """
  Exactly the same as the username, but with casing the user prefers
  """
  displayname: String
  id: ID

  """
  HTML version of the user's profile, should be safe for rendering directly
  """
  profileContentHtml: String

  """
  Markdown version of the user's profile
  """
  profileContentMd: String

  """
  Qualified URL for the user's Discord server
  """
  socialDiscord: String

  """
  Qualified URL for the user's Guilded server
  """
  socialGuilded: String

  """
  Qualified URL for the user's Instagram account
  """
  socialInstagram: String

  """
  Qualified URL for the user's Twitter account
  """
  socialTwitter: String @deprecated(reason: "Use the socials field instead")

  """
  Qualified URL for the user's YouTube account
  """
  socialYoutube: String

  """
  A list of linked social accounts for the user
  """
  socials: [UserSocial]

  """
  Lowercase user identifier
  """
  username: String

  """
  YouTube Intro URL for the user's profile
  """
  youtubeIntroUrl: String
}

"""
A linked social account for a Glimesh user.
"""
type UserSocial {
  id: ID

  """
  Platform unique identifier, usually a ID, made into a string
  """
  identifier: String
  insertedAt: NaiveDateTime

  """
  Platform that is linked, eg: twitter
  """
  platform: String
  updatedAt: NaiveDateTime

  """
  Username for the user on the linked platform
  """
  username: String
}
```