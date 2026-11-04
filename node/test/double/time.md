# Time

## sinon

[API](https://sinonjs.org/concepts/fake-timers/)

Basic usage
```js
import sinon from 'sinon';
const clock = sinon.useFakeTimers(new Date('2019-01-01T05:06:07Z'));
console.log(`now is ${new Date()}`);
clock.restore();
console.log(`now is ${new Date()}`);
```

Sample output
```text
now is Tue Jan 01 2019 06:06:07 GMT+0100 (Central European Standard Time)
now is Wed Nov 04 2026 16:06:42 GMT+0100 (Central European Standard Time)
```