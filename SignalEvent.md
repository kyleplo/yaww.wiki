`SignalEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new SignalEvent(signal);
```

Creates a new `SignalEvent` object.
### Parameters
- `signal` - the newly generated signal (offer or answer).

## Properties
### signal
#### Usage
```js
const evt = new SignalEvent(signal);
const signal = evt.signal;
// signal = RTCSessionDescription
```

The newly generated signal (offer or answer).