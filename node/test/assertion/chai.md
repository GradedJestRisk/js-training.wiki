# Chai

List:
-   [API](https://www.chaijs.com/api/bdd/)
-   [Cheatsheet](https://devhints.io/chai)
-   fail a test `expect.fail('Make test fail')`

[3 assertion styles](https://www.chaijs.com/guide/styles/):
-   assert (node assertion [API](https://nodejs.org/api/assert.html))
-   BDD
    -   expect
    -   should

## Setup

Mind [the setup](https://www.chaijs.com/guide/styles/#should) :
- `expect` is a function ;
- `should` is an object (`should` extends `Object.prototype` with a `should()` function ).

To use `should`, you should call `should()` before writing a test.

### ESM

```js
const chai = require('chai');
const should = chai.should();
```

or

```js
const should = require('chai').should();
const expect = require('chai').expect;
```


### CJS

`expect` only
```js
import {expect} from 'chai';
```

`expect` and `should`
```js
import * as chai from 'chai';

const {expect} = chai;
const should = chai.should();
```


## Extension (plugins)

Curated list:

-   [things](https://www.chaijs.com/plugins/chai-things/) adds support for assertions on array elements
-   [exclude](https://www.chaijs.com/plugins/chai-exclude/) exclude properties in comparison
-   [as-promised](https://www.chaijs.com/plugins/chai-as-promised/) asynchronous
-   [http](https://www.chaijs.com/plugins/chai-http/)
-   [sinon-chai](https://www.chaijs.com/plugins/sinon-chai/) extends assertion for sinon (test double)
-   [chai-fs](https://github.com/chaijs/chai-fs) to test filesystem
-   [chai-string](https://www.chaijs.com/plugins/chai-string/) to test string
