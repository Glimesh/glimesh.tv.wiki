# Overview

[FTL or "Faster Than Light"](https://watchbeam.zendesk.com/hc/en-us/articles/209659623-FTL-Faster-than-Light-streaming-protocol-) is the proprietary protocol developed for Microsoft Mixer in order to reduce the latency of streaming media between the origin (often a streamer using [OBS](https://github.com/obsproject/obs-studio)) and the viewer (often using a web browser).

Using the FTL protocol on the Mixer platform, streamers could often achieve sub-second stream latency.

This is in contrast to services like Twitch.tv, which when operating in "low latency" mode only achieve about 3-5 seconds of latency.

## What Impacts Latency

Traditional streaming services like Twitch.tv utilize [RTMP](https://en.wikipedia.org/wiki/Real-Time_Messaging_Protocol) for ingest (receiving stream data from streamers), and [HLS](https://en.wikipedia.org/wiki/HTTP_Live_Streaming) for viewing streams in the browser.

[RTMP or "Real-Time Messaging Protocol"](https://en.wikipedia.org/wiki/Real-Time_Messaging_Protocol) was a protocol developed by Macromedia for Flash Player in the mid-2000s, and was the popular choice for live streaming content between flash-based software. [Justin.tv](https://en.wikipedia.org/wiki/Justin.tv) utilized this technology before it was rebranded to Twitch.

[HLS or "HTTP Live Streaming"](https://en.wikipedia.org/wiki/HTTP_Live_Streaming) was a protocol developed by Apple in the late 2000s for streaming live media over HTTP, which makes it particularly suitable for browser viewers. 

While the latency for both RTMP and HLS protocols is low enough that it can be considered "live", it is high enough (multiple seconds) that most would not consider it real-time or interactive. This can have implications when viewers are expected to interact with the stream in a time sensitive way such as chatting with stream personalities, or interacting with the streaming experience/game.

There are a few main culprits that introduce latency into the RTMP/HLS pipeline.

### TCP vs UDP Transport

Both RTMP and HLS utilize [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol) as the underlying transport for their data packets.

This protocol is convenient for its mechanisms to ensure that data packets arrive properly and in the proper order. Packets that are lost on their way from the server to the client are re-transmitted, and additional data is provided to assemble the packets in the same order that they were transmitted.

However, these additional mechanisms introduce overhead that makes it unsuitable for applications where latency is critical. In multiplayer games, for example, a constant stream of positional data may be sent from the server to clients, and it is undesirable to re-transmit lost position packets because by the time they arrive, a new position has already been transmitted.

FTL uses the [RTP protocol](https://en.wikipedia.org/wiki/Real-time_Transport_Protocol) (not to be confused with RTMP) for transmitting media. RTP utilizes a [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) transport which does not have the same overhead as TCP.

### HLS Chunking

The [HLS protocol](https://en.wikipedia.org/wiki/HTTP_Live_Streaming) works by dividing the stream into chunks that are downloaded over HTTP by the browser and stitched together to form a continuous stream. The process of chunking introduces latency overhead.

_Note: There are extensions to HLS that promise lower latency, however these are not yet broadly supported_

### FTL: RTP + WebRTC

FTL manages to reduce latency by means of utilizing the RTP protocol for ingest, and the WebRTC protocol for transmission to viewers. Both RTP and WebRTC are real-time, UDP-based transports, allowing the "bits" to take a more direct route from streamer to viewer with reduced overhead at both the transport layer (no TCP overhead) and protocol layer (no HLS chunking overhead).

The consequence of this approach is that FTL is more susceptible to interference from conditions like network jitter.

# The FTL Protocol

The server-side implementation of Mixer's FTL protocol is proprietary and closed-source as of this writing. However, the [client SDK](https://github.com/mixer/ftl-sdk/) is open source, so implementing a custom FTL server that is compatible is possible without much fuss.

## How FTL Works

The FTL protocol operates across two socket connections.

The first is the control connection which is established over a TCP socket. On this connection, details are exchanged for authentication and A/V metadata. 

The second is the media connection which is established over a UDP socket. On this connection, audio and video packets are sent to be processed for streaming. This connection operates in a very similar way to the [RTP protocol](https://en.wikipedia.org/wiki/Real-time_Transport_Protocol).

### FTL Ingest Control Protocol

#### Streaming Token

Before connecting, the client is provided with a "streaming token" in the following format:

```
123456789-aBcDeFgHiJkLmNoPqRsTuVwXyZ123456
```

This streaming token is of two parts separated by a hyphen. The first part is the "channel ID," and the second is the HMAC key used for authentication. 

#### Connection and Handshake

_TODO: Auto ingest mechanism_

The FTL ingest protocol is a simple ASCII-based TCP protocol. 

To connect, the client simply options a TCP socket to the ingest server and sends the following payload

```
HMAC\r\n\r\n
```

_Under construction_

### FTL Media Protocol

_Under construction_