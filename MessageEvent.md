`MessageEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new MessageEvent("hello world");
```

Creates a new `MessageEvent` object.
### Parameters
- `message` - the received message.

## Properties
### message
#### Usage
```js
const evt = new MessageEvent("hello world");
const msg = evt.message;
// msg = "hello world"
```

The received message.