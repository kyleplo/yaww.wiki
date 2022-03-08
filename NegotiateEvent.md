`NegotiateEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new NegotiateEvent(false);
```

Creates a new `NegotiateEvent` object.

NegotiateEvents are cancelable using `preventDefault()`. If cancelled, normal renegotiation will not occur and must be handled.

### Parameters
- `remote` - whether the negotiation was triggered remotely or not

## Properties
### remote
#### Usage
```js
const evt = new NegotiateEvent(false);
const remote = evt.remote;
// remote = false
```

Whether the negotiation was triggered remotely or not.