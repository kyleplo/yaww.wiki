`AnswerEvent` extends and inherits from [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

## Constructor
### Usage
```js
const evt = new AnswerEvent(answer);
```

Creates a new `AnswerEvent` object.
### Parameters
- `answer` - the newly generated answer.

## Properties
### answer
#### Usage
```js
const evt = new AnswerEvent(answer);
const answer = evt.answer;
// answer = RTCSessionDescription
```

The newly generated answer.