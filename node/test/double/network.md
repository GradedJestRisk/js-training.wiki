# Network

## nock

[Code](https://github.com/GradedJestRisk/js-training/tree/master/node/test/test-double)

### set response

```js
const nock = require('node/test/double/network')

const scope = nock('https://api.github.com')
  .get('/repos/atom/atom/license')
  .reply(200, {
    license: {
      key: 'mit',
      name: 'MIT License',
      spdx_id: 'MIT',
      url: 'https://api.github.com/licenses/mit',
      node_id: 'MDc6TGljZW5zZTEz'
    }
  })
```

### assert

```js
// arrange
const GoogleAPICallNock = nock('http://google.com')
  .get('/')
  .reply(200);

// act
callAPI();

// assert
assert.strictEqual(GoogleAPICallNock.isDone() , true);
```

### debug

Will log all incoming requests, and their matching

[Ref](https://github.com/nock/nock#debugging)

```shell
DEBUG=nock.* npm test
```
