Once a WebRTC connection is established, it is relatively smooth sailing unless one of the following happens:
- Renegotiation - the connection needs to transmit information that was not negotiated during the original negotiation process, so it needs to happen again.
- Reconnection - the connection is unintentionally closed for whatever reason, so the connection needs to be remade from the start.

## Renegotiation
If either end of the connection attempts to send something not part of the original negotiation, YAWW will automatically begin renegotiation. If you programmed your signaling logic correctly, you will not need to do anything additional for renegotiation to function. If renegotiation is not working, make sure you read through [the Using a Signaling Server tutorial](./Using-a-Signaling-Server).

YAWW uses a slightly modified version of the "perfect (re)negotiation" strategy for renegotiation. You can learn more about this strategy on [MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Perfect_negotiation). The strategy has been slightly modified to avoid using the rollback feature which is not supported in Safari at the time of writing.

If possible, YAWW will attempt to negotiate without using the signaling server during renegotiation. This makes renegotiation faster and use less bandwidth. If you want to disable this feature for whatever reason, you can do so in the `Connection` constructor:
```js
const conn = new Connection({
  negotiateOverDataChannel: false
});
```

### Common issues with Renegotiation
- Signaling server not accepting additional session descriptions - make sure you program your signaling server to allow session descriptions to be overwritten. You do not need to keep the old ones.
- New signaling information not being sent - make sure you handle [`Connection`'s](./Connection) `signal` event (or `offer` and `answer` events), and the `candidatediscovered` or `allcandidatesdiscovered` events properly.

## Reconnection
As reconnection involves being unable to communicate momentarily, it is a lot harder to handle than renegotiation. Reconnection can occur for a number of reasons, including:
- Temporary loss of an internet connection
- Switching networks or network types
- Switching WiFi routers or cell towers

Reconnection is especially difficult if whatever caused the reconnection also disrupts whatever transport is used for signaling.

YAWW automatically detects when reconnection is needed, and begins it automatically. Make sure your signaling code works for renegotiation before attempting to use it for reconnection.

### Common Issues with Reconnection
- Timeouts - YAWW will consider a connection permanently closed if it does not reconnect within a certain amount of time. While the default values have worked in my testing, you may need to change them depending on your signaling server, and how much downtime your program can tolerate. You can change these values in the `Connection` constructor:
```js
const conn = new Connection({
  reconnectDelay: 1000,// time in milliseconds after disconnection before reconnection is attempted
  reconnectTimeout: 5000 // time in milliseconds until the connection is considered permanently closed
});
```
- Not Re-adding Streams - YAWW will automatically recreate any existing data channels when reconnection occurs, but as streams are used in countless different ways, they are not automatically re-added. You can use `Connection`'s `beforenegotiate` event to know when streams should be added without triggering renegotiation. Make sure that the other end of the connection can also receive the re-added streams appropriately.
- Receiving Signaling Information Without Access to the Server - whatever triggered the reconnection probably also knocked out your connection to the signaling server. YAWW may end up generating signaling information before the signaling server reconnects. You'll need to make sure you cache the signaling information until you can reach the server.