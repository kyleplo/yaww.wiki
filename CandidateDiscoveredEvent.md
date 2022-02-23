`CandidateDiscoveredEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new CandidateDiscoveredEvent(candidate);
```

Creates a new `CandidateDiscoveredEvent` object.
### Parameters
- `candidate` - the newly discovered candidate.

## Properties
### candidate
#### Usage
```js
const evt = new CandidateDiscoveredEvent(candidate);
const candidate = evt.candidate;
// candidate = RTCIceCandidate
```

The newly discovered candidate.