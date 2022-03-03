`PingChangeEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new PingChangeEvent(15);
```

Creates a new `PingChangeEvent` object.
### Parameters
- `ping` - the new ping value.

## Properties
### ping
#### Usage
```js
const evt = new PingChangeEvent(15);
const ping = evt.ping;
// ping = 15
```

The new ping value.

#### Possible Values
- A `Number` - the new ping value in milliseconds.
- `null` - no ping is available - this could mean the connection is not established, or the initial ping calculation has not completed yet