`StreamAddedEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new StreamAddedEvent(stream);
```

Creates a new `StreamAddedEvent` object.
### Parameters
- `stream` - the newly added stream.

## Properties
### stream
#### Usage
```js
const evt = new StreamAddedEvent(stream);
const stream = evt.stream;
// stream = MediaStream
```

The newly added stream.