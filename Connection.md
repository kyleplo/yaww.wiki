`Connection` extends and inherits from [EventTarget](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget)

## Constructor
### Usage
```js
const conn = new Connection({
  rtc: {...},
  pingInterval: 1000,
  disconnectTimeout: 1500,
  negotiateOverDataChannel: true,
  reconnectDelay: 1000,
  reconnectTimeout: 5000
});
```
Creates a new `Connection` object.
### Parameters
`configuration` - configuration object - optional
- `rtc` - configuration to be passed into the internal `RTCPeerConnection`. See [the `RTCPeerConnection` constructor](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/RTCPeerConnection) for a description.
- `pingInterval` - time in milliseconds between checking ping time between clients - defaults to 1000 (1 second).
- `disconnectTimeout` - time in milliseconds that the connection will wait before automatically closing the connection, effectively the maximum ping time before the connection closes - defaults to 1500 (1.5 seconds).
- `negotiateOverDataChannel` - allows the sending of signaling messages over the internal data channel if it is open - events will not be fired for signals handled by this - defaults to true.
- `reconnectDelay` - time in milliseconds between disconnection and attempting to reconnect - defaults to 1000 (1 second), may need to be increased for slower signaling servers.
- `reconnectTimeout` - time in milliseconds between disconnection and declaring the connection permanently closed - defaults to 5000 (5 seconds), may need to be increased for slowing signaling servers.

## Static Methods
### generateRandomId
#### Usage
```js
const id = Connection.generateRandomId();
// id = "vxtk9n4vrteh"
```
Generates a random ID, used internally for generating data channel labels.
#### Return Value
`String` - the randomly generated ID

## Properties
### signalingState
#### Usage
```js
const conn = new Connection();
const state = conn.signalingState;
// state = "closed"
```
The current state of the connection's signaling process.

Use [the `signalingstatechange` event](#signalingstatechange) to detect when this value changes.
#### Possible Values
- `"closed"` - the connection is not connected and not in the process of negotiation.
- `"awaiting-offer"` - the connection is waiting for an offer, either created using [`offer`](#offer) or received using [`receiveOffer`](#receiveoffer).
- `"awaiting-answer"` - the connection is waiting for an answer to be received using [`receiveAnswer`](#receiveanswer).
- `"negotiating"` - the connection is waiting for enough ICE candidates to be exchanged for a successful connection.
- `"reconnecting"` - the connection is not connected and is waiting to be reconnected.
- `"complete"` - the connection is connected and not in the process of negotiation.

### ping
#### Usage
```js
const conn = new Connection();
const ping = conn.ping;
// ping = 1
```
The round-trip time in milliseconds between the two ends of the connection.

Use [the `pingchange` event](#pingchange) to detect when this value changes.
#### Possible Values
- A `Number` - the round-trip time in milliseconds between the two ends of the connection.
- `null` - no ping is available - this could mean the connection is not established, or the initial ping calculation has not completed yet

### polite
#### Usage
```js
const conn = new Connection();
// conn.polite = true
conn.offer();
// conn.polite = false
```
Whether this end of the connection is considered "polite" or not for ["perfect (re)negotiation"](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Perfect_negotiation). Will be `true` on one end and `false` on the other end.

When setting this, make sure it is updated on both ends of the connection.

## Methods
### init
#### Usage
```js
const conn = new Connection();
conn.init();
```
Initializes the internal [`RTCPeerConnection`](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection). Must be called once for every `Connection` object, as well as if the `Connection` object needs to be reused.

It is recommended that all events are registered and data channels/streams are created **before** calling this. That makes sure events can fire as soon as the connection begins, and simplifies the signaling process as data channels/streams can be included in the initial signaling data instead of as renegotiation.

### addTrack
#### Usage
```js
const conn = new Connection();
const sender = conn.addTrack(track, stream);
// sender = RTCRtpSender
```
Adds a [`MediaStreamTrack`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack) to be broadcast over the connection.

Calling this after the signaling process has started will trigger renegotiation.
#### Parameters
- `track` - the [`MediaStreamTrack`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack) to broadcast
- `stream` - the [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) that the track belongs to - if broadcasting multiple tracks from the same stream, using [`addStream`](#addstream) may be easier.

#### Return Value
[`RTCRtpSender`](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender) - the sender used to send this track - pass this to [`removeTrack`](#removetrack) to stop broadcasting the track.

### removeTrack
#### Usage
```js
const conn = new Connection();
conn.removeTrack(track);
```
Removes a track from the connection, effectively stops the broadcast of that track.

#### Parameters
- `sender` - the [`RTCRtpSender`](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender) associated with the track - this is returned by [`addTrack`](#addtrack).

### addStream
#### Usage
```js
const conn = new Connection();
const senders = conn.addStream(stream);
// senders = [RTCRtpSender, ...]
```
Adds all of the tracks in a [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) to be broadcast over the connection.

Calling this after the signaling process has started will trigger renegotiation.
#### Parameters
- `stream` - the [`MediaStream`](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream) to broadcast

#### Return Value
[`[RTCRtpSender, ...]`](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender) - an array of sender objects used to send the stream - pass this to [`removeStream`](#removestream) to stop broadcasting the stream.

### removeStream
#### Usage
```js
const conn = new Connection();
conn.removeStream(sender);
```
Removes a stream from the connection, effectively stops the broadcast of that stream.

#### Parameters
- `senders` - an array of [`RTCRtpSender`](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender)s associated with the stream - this is returned by [`addStream`](#addstream).

### offer
#### Usage
```js
const conn = new Connection(false);
const offer = await conn.offer();
// offer = {...}
```
Generates an offer object and applies it to the connection.

#### Parameters
- `renegotiate` - optional - should the connection restart the signaling process and forget previous signaling information.

#### Return Value
`Promise` - resolves with the offer object once it is ready.

As renegotiation can also occur automatically, it is better to handle [the `offer` event](#offer-1) for signaling instead of relying on this return value.

### receiveOffer
#### Usage
```js
const conn = new Connection();
const answer = await conn.receiveOffer(offer);
// answer = {...}
```
Applies a remote offer and generates and applies the answer to the connection.

#### Parameters
- `offer` - the offer to apply

#### Return Value
`Promise` - resolves with the answer object once it is ready.

As renegotiation can also occur automatically, it is better to handle [the `answer` event](#answer-1) for signaling instead of relying on this return value.

### receiveAnswer
#### Usage
```js
const conn = new Connection();
conn.receiveAnswer(answer);
```

Applies a remote answer object to the connection.

#### Parameters
- `answer` - the answer to apply

### receiveSignal
#### Usage
```js
const conn = new Connection();
conn.receiveSignal(signal);
```

Applies a remote answer signaling object of either type to the connection.

See [`receiveOffer`](#receiveoffer) and [`receiveAnswer`](#receiveanswer) for parameters and return value.

### receiveIceCandidate
#### Usage
```js
const conn = new Connection();
conn.receiveIceCandidate(candidate);
```

Applies a remote ICE candidate to the connection.

If this is called before the negotiation process begins, the ICE candidate is saved until negotiation begins.

#### Parameters
- `candidate` - the ICE candidate to apply

### createDataChannel
#### Usage
```js
const conn = new Connection();
const dataChannel = conn.createDataChannel("label");
// dataChannel = DataChannel
```

Creates a data channel to be broadcast over the connection.

#### Parameters
- `label` - optional - unique string used to identify the data channel - defaults to string generates by [`Connection.generateRandomId`](#generaterandomid)

#### Return Value
[`DataChannel`](./DataChannel) - the newly created data channel

### close
#### Usage
```js
const conn = new Connection();
conn.close();
```
Closes the connection.

## Events
### `signalingstatechange`
```js
const conn = new Connection();
conn.addEventListener("signalingstatechange", e => {
  // e = SignalingStateChangeEvent
});
```

Fires whenever [the `signalingState` property](#signalingstate) changes.

Event listener is called with a [SignalingStateChangeEvent](./SignalingStateChangeEvent) object.

### `candidatediscovered`
```js
const conn = new Connection();
conn.addEventListener("candidatediscovered", e => {
  // e = CandidateDiscovedEvent
});
```

Fires whenever a new ICE candidate is discovered.

Event listener is called with a [CandidateDiscoveredEvent](./CandidateDiscoveredEvent) object.

### `allcandidatesdiscovered`
```js
const conn = new Connection();
conn.addEventListener("allcandidatesdiscovered", e => {
  // e = AllCandidatesDiscovedEvent
});
```

Fires whenever all ICE candidates are discovered during a negotiation cycle. This event can fire multiple times per connection if renegotiation occurs.

Event listener is called with a [AllCandidatesDiscoveredEvent](./AllCandidatesDiscoveredEvent) object.

### `datachannel`
```js
const conn = new Connection();
conn.addEventListener("datachannel", e => {
  // e = DataChannelEvent
});
```

Fires whenever a new data channel is created, either remotely or locally using [`createDataChannel`](#createdatachannel).

Event listener is called with a [DataChannelEvent](./DataChannelEvent) object.

### `beforenegotiate`
```js
const conn = new Connection();
conn.addEventListener("beforenegotiate", e => {
  // e = BeforeNegotiateEvent
});
```

Fires before normal negotiation occurs. Use this event to register data channels and streams.

Event listener is called with a [BeforeNegotiateEvent](./BeforeNegotiateEvent) object.

### `negotiate`
```js
const conn = new Connection();
conn.addEventListener("negotiate", e => {
  // e = NegotiateEvent
});
```

Fires whenever (re)negotiation occurs.

Event listener is called with a [NegotiateEvent](./NegotiateEvent) object.

### `streamadded`
```js
const conn = new Connection();
conn.addEventListener("streamadded", e => {
  // e = StreamAddedEvent
});
```

Fires whenever a new stream is received.

Event listener is called with a [StreamAddedEvent](./StreamAddedEvent) object.


### `answer`
```js
const conn = new Connection();
conn.addEventListener("answer", e => {
  // e = AnswerEvent
});
```

Fires whenever an answer is generated.

Event listener is called with an [AnswerEvent](./AnswerEvent) object.

### `offer`
```js
const conn = new Connection();
conn.addEventListener("offer", e => {
  // e = OfferEvent
});
```

Fires whenever an offer is generated.

Event listener is called with an [OfferEvent](./OfferEvent) object.

### `signal`
```js
const conn = new Connection();
conn.addEventListener("signal", e => {
  // e = OfferEvent
});
```

Fires whenever an offer or answer is generated.

Event listener is called with a [SignalEvent](./SignalEvent) object.

### `pingchange`
```js
const conn = new Connection();
conn.addEventListener("pingchange", e => {
  // e = PingChangeEvent
});
```

Fires whenever [the `ping` property](#ping) changes.

Event listener is called with a [PingChangeEvent](./PingChangeEvent) object.

### `icecandidateerror`
```js
const conn = new Connection();
conn.addEventListener("icecandidateerror", e => {
  // e = IceCandidateErrorEvent
});
```

Fires whenever an error occurs while generating ICE candidates.

Event listener is called with a [IceCandidateErrorEvent](./IceCandidateErrorEvent) object.