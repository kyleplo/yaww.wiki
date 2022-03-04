`ConnectionStateChangeEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new ConnectionStateChangeEvent("closed", "disconnected");
```

Creates a new `ConnectionStateChangeEvent` object.
### Parameters
- `connectionState` - the state that the connection changed to.
- `reason` - the reason that the connection state changed.

## Properties
### connectionState
#### Usage
```js
const evt = new ConnectionStateChangeEvent("closed", "disconnected");
const state = evt.connectionState;
// state = "closed"
```

The state that the connection changed to.

#### Possible Values
- `"closed"` - the connection is not connected or in the process of connecting
- `"awaiting-offer"` - the connection is waiting for an offer, either created using [`offer`](./Connection#offer) or received using [`receiveOffer`](./Connection#receiveoffer).
- `"awaiting-answer"` - the connection is waiting for an answer to be received using [`receiveAnswer`](./Connection#receiveanswer).
- `"negotiating"` - the connection is waiting for enough ICE candidates to be exchanged for a successful connection.
- `"connected"` - the connection is connected and stable, and can be used to transmit information.

### reason
#### Usage
```js
const evt = new ConnectionStateChangeEvent("closed", "disconnected");
const reason = evt.reason;
// reason = "disconnected"
```

The reason that the connection state changed.

#### Possible Values
- `"connected"` - the connection has been established.
- `"disconnected"` - the connection has been broken.
- `"internal-disconnected"` - the internal data channel (currently only used for ping calculations) has been broken.
- `"error"` - some form of error has occurred. More information is usually in the console.
- `"internal-error"` - some form of error has occurred within the internal data channel.
- `"signaling"` - additional signaling information has been applied.
- `"ice-failed"` - the connection cannot be made as there are no ICE candidates compatible with both ends of the connection.
- `"timeout"` - the connection has not been responsive for the defined timeout (see [the `Connection` constructor](./Connection#parameters))