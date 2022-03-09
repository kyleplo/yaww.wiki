`DataChannel` extends and inherits from [EventTarget](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget)

## Constructor
### Usage
```js
const dat = new DataChannel(dataChannel, false);
```

Creates a new `DataChannel` object.

### Parameters
- `dataChannel` - the underlying [`RTCDataChannel`](https://developer.mozilla.org/en-US/docs/Web/API/RTCDataChannel)
- `remote` - whether the data channel was created remotely or not - optional, defaults to false

## Properties
### label
#### Usage
```js
const dat = new DataChannel(dataChannel, false);
const label = dat.label;
// label = "..."
```

The label assigned to the data channel.

#### Possible Values
- A `String` - the label assigned to the data channel.

### remote
#### Usage
```js
const dat = new DataChannel(dataChannel, true);
const remote = dat.remote;
// remote = true
```

Whether the data channel was created remotely or not.

#### Possible Values
- `true` - the data channel was created remotely.
- `false` - the data channel was created locally.

### connectionState
#### Usage
```js
const dat = new DataChannel(dataChannel, false);
const state = dat.connectionState;
// state = "closed"
```

The current state of the connection.

Use [the `connectionstatechange` event](#connectionstatechange) to detect when this value changes.

#### Possible Values
- `"closed"` - the data channel can not transmit information. Any calls to [`send`](#send) will be cached until the data channel opens.
- `"open"` - the data channel can transmit information.

## Methods
### send
#### Usage
```js
const dat = new DataChannel(dataChannel, false);
dat.send("hello world");
```

Sends data over the data channel, or caches it if the data channel is closed.

#### Parameters
- `message` - the message to send - see [the underlying method](https://developer.mozilla.org/en-US/docs/Web/API/RTCDataChannel/send) for the types of data that can be sent.

### close
```js
const dat = new DataChannel(dataChannel, false);
dat.close();
```

Closes the data channel.

## Events
### `connectionstatechange`
```js
const dat = new DataChannel(dataChannel, false);
dat.addEventListener("connectionstatechange", e => {
  // e = ConnectionStateChangeEvent
});
```

Fires whenever [the `connectionState` property](#connectionState) changes.

Event is called with a [ConnectionStateChangeEvent](./ConnectionStateChangeEvent) object.

### `message`
```js
const dat = new DataChannel(dataChannel, false);
dat.addEventListener("message", e => {
  // e = DataMessageEvent
});
```

Fires whenever a message is received over the data channel.

Event is called with a [DataMessageEvent](./DataMessageEvent) object.