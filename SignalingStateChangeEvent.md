`SignalingStateChangeEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new SignalingStateChangeEvent("closed", "disconnected", target);
```

Creates a new `SignalingStateChangeEvent` object.
### Parameters
- `signalingState` - the state that the signaling process changed to.
- `reason` - the reason that the connection state changed.
- `target` - the object that the event is targeting.

## Static Properties
### fatalReasons
#### Usage
```js
const fatalReasons = SignalingStateChangeEvent.fatalReasons;
// fatalReasons = ["negotiation-failed", "connect-timeout", "closed"]
```

The `reason` values that are considered fatal and will set the `fatal` property to `true`.

#### Possible Values
- An `Array` containing the `reason` values that are considered fatal

## Properties
### signalingState
#### Usage
```js
const evt = new SignalingStateChangeEvent("closed", "disconnected", target);
const state = evt.signalingState;
// state = "closed"
```

The state that the signaling process changed to.

#### Possible Values
- `"closed"` - the connection is not connected and not in the process of negotiation.
- `"awaiting-offer"` - the connection is waiting for an offer, either created using [`offer`](./Connection#offer) or received using [`receiveOffer`](./Connection#receiveoffer).
- `"awaiting-answer"` - the connection is waiting for an answer to be received using [`receiveAnswer`](./Connection#receiveanswer).
- `"negotiating"` - the connection is waiting for enough ICE candidates to be exchanged for a successful connection.
- `"reconnecting"` - the connection is not connected and is waiting to be reconnected.
- `"complete"` - the connection is connected and not in the process of negotiation.

### reason
#### Usage
```js
const evt = new SignalingStateChangeEvent("closed", "disconnected", target);
const reason = evt.reason;
// reason = "disconnected"
```

The reason that the signaling state changed.

#### Possible Values
- `"init"` - the connection was (re)initiated.
- `"signaling-begin"` - the signaling process has started.
- `"local-description-received"` - the local description has been received, indicating that the connection is ready to accept the remote description.
- `"remote-description-received"` - the remote description has been received, indicating that the connection to negotiate.
- `"legacy-signaling"` - a legacy signaling message was received which YAWW does not support.
- `"negotiating"` - the negotiation of ICE candidates has begun.
- `"negotiation-finished"` - the negotiation processes has completed.
- `"negotiation-failed"` - no valid ICE candidates could be found, indicating that the connection is impossible with the current configuration and network conditions.
- `"local-internal-opened"` - the local internal data channel has been opened, indicating that negotiation has been completed.
- `"local-internal-closed"` - the local internal data channel has been closed, indicating that the connection is no longer connected.
- `"local-internal-timeout"` - no communication has occurred over the local internal data channel within the configured timeout, indicating that the connection is no longer connected.
- `"remote-internal-opened"` - the remote internal data channel has been opened, indicating that the negotiation has been completed.
- `"remote-internal-closed"` - the remote internal data channel has been closed, indicating that the connection is no longer connected.
- `"remote-internal-timeout"` - no communication has occurred over the local internal data channel within the configured timeout, indicating that the connection is no longer connected.
- `"connect-timeout"` - connection has not occurred within the configured timeout.
- `"reconnection"` - the connection has been disconnected unintentionally and is trying to reconnect.
- `"disconnected"` - the browser has detected that the connection is no longer connected.
- `"closed"` - the connection has been closed intentionally.

### fatal
#### Usage
```js
const evt = new SignalingStateChangeEvent("closed", "connect-timeout", target);
const fatal = evt.fatal;
// fatal = true
```

Whether the signaling state change indicates a fatal connection error.

#### Possible Values
- `true` - the signaling state change indicates a fatal connection error.
- `false` - the signaling state change does not indicate a fatal connection error.