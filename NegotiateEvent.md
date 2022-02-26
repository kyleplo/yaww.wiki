`NegotiateEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new NegotiateEvent();
```

Creates a new `NegotiateEvent` object.

NegotiateEvents are cancelable using `preventDefault()`. If cancelled, normal renegotiation will not occur and must be handled.