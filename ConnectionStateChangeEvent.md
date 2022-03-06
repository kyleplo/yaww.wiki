`ConnectionStateChangeEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new ConnectionStateChangeEvent("open", "opened", target);
```

Creates a new `ConnectionStateChangeEvent` object.
### Parameters
- `connectionState` - the state that the connection changed to.
- `reason` - the reason that the connection state changed.
- `target` - the object that this event is targeting.

## Properties
### connectionState
#### Usage
```js
const evt = new ConnectionStateChangeEvent("open", "opened", target);
const state = evt.connectionState;
// state = "open"
```

The state that the connection changed to.

#### Possible Values
- `"open"` - the connection is connected and stable, and can be used to transmit information.
- `"closed"` - the connection is not connected or in the process of connecting.

### reason
#### Usage
```js
const evt = new ConnectionStateChangeEvent("open", "opened", target);
const reason = evt.reason;
// reason = "opened"
```

The reason that the connection state changed.

#### Possible Values
- `"opened"` - the connection has been established.
- `"closed"` - the connection has been broken.