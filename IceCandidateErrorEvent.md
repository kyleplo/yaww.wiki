`IceCandidateErrorEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new IceCandidateErrorEvent(error);
```

Creates a new `IceCandidateErrorEvent` object.
### Parameters
- `error` - the underlying [RTCPeerConnectionIceErrorEvent](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnectionIceErrorEvent).

## Properties
### address
#### Usage
```js
const evt = new PingChangeEvent(error);
const address = evt.address;
// address = "0.0.0.0"
```

The IP address involved in the error, if any.

### errorCode
#### Usage
```js
const evt = new PingChangeEvent(error);
const errorCode = evt.errorCode;
// errorCode = 701
```

The error code for the error.

#### Possible Values
- `701` - indicates that no specified STUN or TURN server can be reached.
- A `Number` other than `701` - The STUN error code (see [the STUN specification](https://www.iana.org/assignments/stun-parameters/stun-parameters.xhtml#stun-parameters-6))

### errorText
#### Usage
```js
const evt = new PingChangeEvent(error);
const errorText = evt.errorText;
// errorText = "..."
```

The error text returned by the server, or returned by the browser if no STUN or TURN server can be reached.

### port
#### Usage
```js
const evt = new PingChangeEvent(error);
const port = evt.port;
// port = 3478
```

The port of the server involved in the error, if any.

### url
#### Usage
```js
const evt = new PingChangeEvent(error);
const url = evt.url;
// url = "stun:..." or "turn:..."
```

The URL of the server involved in the error, if any.