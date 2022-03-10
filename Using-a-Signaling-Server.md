WebRTC does not provide a standard for signaling server protocols, as there are so many different possible configurations that you could want. I have chosen to take the same approach for YAWW, and make it server-agnostic. I tried my best to make implementing a signaling server as simple as possible, without limiting what you can do with it.

In every WebRTC connection, there are two pieces of information that are exchanged over the signaling server:
- The session descriptions - these include the configuration of each end of the connection, including the types of data (CODECs, MIME types, etc.) that that end of the connection can accept.
- The ICE candidates - these include information about the networking capabilities of each end the connection, such as IP addresses, port numbers, and transport methods.

## Session Descriptions
A minimum of two session descriptions are exchanged during a WebRTC connection: the offer from the initiator of the connection, and the answer from the other end. Additional session descriptions are needed if [renegotiation or reconnection](./Handling-Renegotiation-and-Reconnection) occurs.

The [`Connection`](./Connection) object has a `signal` event, which fires whenever a session description needs to be sent over the signaling server. It works like this:
```js
const conn = new Connection();
conn.addEventListener("signal", e => {
  // e = SignalEvent
  // e.signal = RTCSessionDescription
});
```

The [RTCSessionDescription](https://developer.mozilla.org/en-US/docs/Web/API/RTCSessionDescription) object is the actual session description that needs to be sent. In this form, it can not be sent; it needs to be converted to JSON first:
```js
conn.addEventListener("signal", e => {
  sendSessionDescriptionToSignalingServer(e.signal.toJSON());
});
```

You will need to program your signaling server to receive this information, and send it to the correct place. Once the session description is received on the other end of the connection, it can be applied like this:
```js
function onSessionDescriptionReceivedFromSignalingServer(sessionDescription){
  conn.receiveSignal(sessionDescription);
}
```

## ICE Candidates
One or more ICE candidates are generated every time the connection is initialized, or during reconnection.

The `Connection` object has a `candidatediscovered` event, which fires every time an ICE candidate is discovered and needs to be sent over the signaling server. It works like this:
```js
const conn = new Connection();
conn.addEventListener("candidatediscovered", e => {
  // e = CandidateDiscoveredEvent
  // e.candidate = RTCIceCandidate
});
```

Similar to session descriptions, the [RTCIceCandidate](https://developer.mozilla.org/en-US/docs/Web/API/RTCIceCandidate) object is the actual ICE candidate, and it needs to be converted to JSON before sending.
```js
conn.addEventListener("candidatediscovered", e => {
  sendIceCandidateToSignalingServer(e.candidate.toJSON());
});
```

You can also use the `allcandidatesdiscovered` event, which fires once all of the ICE candidates are discovered. This will make your signaling process slightly slower, but also simpler and use less bandwidth. It works like this:
```js
const conn = new Connection();
conn.addEventListener("allcandidatesdiscovered", e => {
  // e = AllCandidatesDiscoveredEvent
  // e.candidates = [RTCIceCandidate, RTCIceCandidate, ...]
});
```

You will need to program your signaling server to receive this information, and send it to the correct place. Once the ICE candidates are received on the other end of the connection, it can be applied like this:
```js
function onIceCandidateReceivedFromSignalingServer(iceCandidate){
  conn.receiveIceCandidate(iceCandidate);
}
```

## Other Signaling Server Logic
While this is it for what YAWW does in terms of signaling, there is much more you will need to consider for your signaling server:
- What protocol will you use to transfer the data?
- What information will users use to connect? - Will you provide some form of ID or link?
- How will your signaling server respond if one user disconnects?

## How the Demo Signaling Server Works
```js
const ws = require("ws");
const wss = new ws.Server({port: 7071});

var connections = {};
```

The signaling server included in several of the YAWW demos is a simple example of a signaling server, written in Node.js, using WebSockets as a transport. It works by maintaining a database of all connected users, and their session descriptions and ICE candidates. An `Object` is used as a database for this demonstration, in a real scenario a proper database should be used.

```js
wss.on("connection", s => {
    const randomId = Date.now().toString(36).slice(-3) + Math.random().toString(36).slice(-3);
    connections[randomId] = {
        id: randomId,
        socket: s,
        candidates: [],
        sdp: "",
        peer: ""
    }
    s.send(JSON.stringify({
        type: "id",
        data: randomId
    }));
```

The majority of the signaling server's code is enclosed in the WebSocket's `connection` event handler. The connection is assigned a random ID, and then added to the database. The ID is sent back to the new connection, as the other peer will need that ID to make a connection.

```js
    s.on("message", ms => {
        const m = JSON.parse(ms);
        if(m.type === "iceCandidate"){
           if(connections[randomId].peer){
               connections[connections[randomId].peer].socket.send(JSON.stringify({
                   type: "iceCandidate",
                   data: m.data
               }));
           }else{
               connections[randomId].candidates.push(m.data);
           }
        }else if(m.type === "sdp"){
            if(connections[randomId].peer){
                connections[connections[randomId].peer].socket.send(JSON.stringify({
                    type: "sdp",
                    data: m.data
                }))
            }else{
                connections[randomId].sdp = m.data;
            }
```

When a message is received over the WebSocket, the server determines the type of message and takes the appropriate action. When an ICE candidate or session description is received, the information is sent to the other peer if it exists, or saved in the database to be sent later.

```js
        }else if(m.type === "join"){
            if(connections[m.data] && !connections[m.data].peer){
                connections[randomId].peer = m.data;
                connections[m.data].peer = randomId;

                if(connections[randomId].candidates){
                    connections[randomId].candidates.forEach(c => {
                        connections[m.data].socket.send(JSON.stringify({
                            type: "iceCandidate",
                            data: c
                        }))
                    });
                    connections[randomId].candidates = [];
                }
                if(connections[randomId].sdp){
                    connections[m.data].socket.send(JSON.stringify({
                        type: "sdp",
                        data: connections[randomId].sdp
                    }));
                    connections[randomId].sdp = "";
                }

                if(connections[m.data].candidates){
                    connections[m.data].candidates.forEach(c => {
                        connections[randomId].socket.send(JSON.stringify({
                            type: "iceCandidate",
                            data: c
                        }))
                    });
                    connections[m.data].candidates = [];
                }
                if(connections[m.data].sdp){
                    connections[randomId].socket.send(JSON.stringify({
                        type: "sdp",
                        data: connections[m.data].sdp
                    }));
                    connections[m.data].sdp = "";
                }
            }
        }
```

When a peer requests to join another peer, the peers are added to each others' database entries, and their cached signaling information, if any is exchanged.

```js
    s.on("close", () => {
        if(connections[randomId].peer){
            const peer = connections[connections[randomId].peer];
            peer.peer = "";
            peer.candidates = [];
            peer.sdp = "";
        }
        delete connections[randomId];
    });
});
```

When a connection is closed, the connection is deleted from the database. If that connection had a connected peer, the peer's entry is reset, although not deleted so that a new connection can be made.