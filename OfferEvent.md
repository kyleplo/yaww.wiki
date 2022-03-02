`OfferEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new OfferEvent(offer);
```

Creates a new `OfferEvent` object.
### Parameters
- `offer` - the newly generated offer.

## Properties
### offer
#### Usage
```js
const evt = new OfferEvent(offer);
const offer = evt.offer;
// offer = RTCSessionDescription
```

The newly generated offer.