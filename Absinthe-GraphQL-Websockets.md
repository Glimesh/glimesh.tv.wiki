This page is a working draft. The messaging protocol is based on Phoenix's Channels, which are intended to be lightweight and quick to parse. You can find an example here: https://github.com/phoenixframework/phoenix/blob/cf098e9cf7a44ee6479d31d911a97d3c7430c6fe/assets/test/serializer_test.js#L5

Connection String: `wss://glimesh.tv/api/socket/websocket?vsn=2.0.0&token=1234`

## Connect to socket
```
SEND ["6","6","__absinthe__:control","phx_join",{}]
RECV ["6","6","__absinthe__:control","phx_reply",{"response":{},"status":"ok"}]
```

## Subscribing
```
SEND ["6","7","__absinthe__:control","doc",{"query":"\nsubscription {\n chatMessage(channelId: \"2\") {\n user { \n username\n avatar\n }\n message\n }\n }\n","variables":{}}]
```
This subscriptionId is what you need to keep track of to know what subscription you're getting a response for
```
RECV ["6","7","__absinthe__:control","phx_reply",{"response":{"subscriptionId":"__absinthe__:doc:-576460752303359925:4C7490D16D0F89B39B11064D4511DF2FFACA80B49254FFAAE4EC680C8E78F8A0"},"status":"ok"}]
```

## Listening for events
Whenever an event is triggered, you'll get the subscription response, combine it with the subscriptionId above to know what you're listening to
```
RECV [null,null,"__absinthe__:doc:-576460752303372957:4C7490D16D0F89B39B11064D4511DF2FFACA80B49254FFAAE4EC680C8E78F8A0","subscription:data",{"result":{"data":{"chatMessage":{"message":"Example message!","user":{"avatar":"/uploads/avatars/clone1018.png?v=63762659636","username":"clone1018"}}}},"subscriptionId":"__absinthe__:doc:-576460752303372957:4C7490D16D0F89B39B11064D4511DF2FFACA80B49254FFAAE4EC680C8E78F8A0"}]
```

## Running normal GraphQL Queries
```
SEND ["6","7","__absinthe__:control","doc",{"query":"query { myself { username } }","variables":{}}]
RECV ["6","7","__absinthe__:control","phx_reply",{"response":{"data":{"myself":{"username":"clone1018"}}},"status":"ok"}]
```

## Respond to periodic heartbeat
```
SEND [null,"8","phoenix","heartbeat",{}]
RECV [null,"8","phoenix","phx_reply",{"response":{},"status":"ok"}]
```