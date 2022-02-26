`DataChannelEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new DataChannelEvent(channel, false);
```

Creates a new `DataChannelEvent` object.
### Parameters
- `channel` - the new data channel.
- `remote` - whether the channel was created remotely or not.

## Properties
### channel
#### Usage
```js
const evt = new DataChannelEvent(channel, false);
const channel = evt.channel;
// channel = DataChannel
```

The new data channel.
### remote
#### Usage
```js
const evt = new DataChannelEvent(channel, false);
const remote = evt.remote;
// remote = false
```
Whether the channel was created remotely or not.