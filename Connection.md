`Connection` extends and inherits from [EventTarget](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget)

## Constructor
```js
new Connection(c)
```

### Parameters
`c` - configuration object - optional
- `rtc` - configuration to be passed into the internal `RTCPeerConnection`. See [the `RTCPeerConnection` constructor](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/RTCPeerConnection) for a description.
- `pingInterval` - time in milliseconds between checking ping time between clients - defaults to 1000 (1 second).
- `disconnectTimeout` - 