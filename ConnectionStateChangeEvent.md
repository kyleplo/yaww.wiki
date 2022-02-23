`ConnectionStateChangeEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new ConnectionStateChangeEvent("closed");
```

Creates a new `ConnectionStateChangeEvent` object.
### Parameters
- `connectionState` - the state that the connection changed to.

## Properties
### connectionState
#### Usage
```js
const evt = new ConnectionStateChangeEvent("closed");
const state = evt.connectionState;
// state = "closed"
```

The state that the connection changed to.

#### Possible Values
- `"closed"` - the connection is not connected or in the process of connecting
- `"awaiting-offer"` - the connection is waiting for an offer, either created using [`offer`](./Connection#offer) or received using [`receiveOffer`](./Connection#receiveoffer).
- `"awaiting-answer"` - the connection is waiting for an answer to be received using [`receiveAnswer`](./Connection#receiveanswer).
- `"negotiating"` - the connection is waiting for enough ICE candidates to be exchanged for a successful connection.
- `"ice-failed"` - the connection cannot be made as there are no ICE candidates compatible with both ends of the connection.
- `"connected"` - the connection is connected and stable, and can be used to transmit information.