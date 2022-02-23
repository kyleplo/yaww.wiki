`AllCandidatesDiscoveredEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new AllCandidatesDiscoveredEvent(candidates);
```

Creates a new `AllCandidatesDiscoveredEvent` object.
### Parameters
- `candidates` - an array of the newly discovered candidates.

## Properties
### candidates
#### Usage
```js
const evt = new AllCandidatesDiscoveredEvent(candidates);
const candidates = evt.candidates;
// candidates = [RTCIceCandidate, ...]
```

An array of the newly discovered candidates.