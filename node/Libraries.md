# Overview

List:

- network:
  - make http calls: [axios](https://github.com/axios/axios)
- git hooks:
  - [husky](https://github.com/typicode/husky)
  - [lint-staged](https://github.com/okonet/lint-staged)
- handle HTTP exception: [boom.js](https://hapi.dev/family/boom/)
- handle separate config files:
  - [dot.env](https://github.com/motdotla/dotenv)
  - [convict](https://github.com/mozilla/node-convict)
- dependency injection: [awilix](https://github.com/jeffijoe/awilix)
- test
  - general-purpose
    - jest
    - QUnit
  - runner
    - [mocha](https://github.com/GradedJestRisk/js-training/wiki/mocha)
  - spy and mock
    - sinon
  - assertion
    - [chai](https://github.com/GradedJestRisk/js-training/wiki/chai) ( plugings: things, promise, http)
  - coverage
    - [istanbul](https://github.com/istanbuljs/nyc)
  - openAPI spec
    - dredd
    - [list](https://openapi.tools/#testing)
  - mutation
    - [stryker](https://stryker-mutator.io/)
  - http
    - [supertest](https://github.com/visionmedia/supertest)
    - [mock http calls](https://github.com/nock/nock)
- [lint](https://github.com/GradedJestRisk/js-training/wiki/Lint)
  - eslint
  - standard
  - lint-staged
  - prettier
  - editorconfig
- security
  - [eslint-security](https://github.com/nodesecurity/eslint-plugin-security)
- routing
  - [find my way](https://github.com/delvedor/find-my-way)
- development
  - watch for changes: [nodemon](https://www.npmjs.com/package/nodemon)
- environment
  - environment variable:
    - dotenv
    - dotenv-cli
- string
  - count: [letter-count](https://www.npmjs.com/package/letter-count): `node -e "console.dir(require('letter-count').countFromFile('./package.json'));"`
- logging
  - [bunyan](https://github.com/trentm/node-bunyan#levels) (can\'t log level in strings, see [here](https://github.com/trentm/node-bunyan/issues/194))
  - [pino](https://github.com/pinojs/pino)

# Environment

[Code sample here](http://github.com/GradedJestRisk/js-training/blob/master/node/npm/env-var/package.json)

## 12-factor app

[12factor](https://12factor.net/config) recommend to store configuration in the environment, not in the codebase. One way to do so is to use environment variables to pass configuration. Your application should not load them, but just read them.

Tradeoffs for local development include .env file (see below). Still, they use local-scope variable so mitigate risks. If you tried to handle configuration with npm script, you may try globals with npm, but it wouldn\'t work.

Why ?

- in Linux, you can\'t mutate globals globally, as they are not shared, merely copied.
- npm create a subshell each time it executes

So do not create any npm script this way `scripts: { "setup": "export FOO=bar"}`

2 solutions:

- do not follow 12-factor and use node .env libraries (see below)
- use docker and OS-level tools like [direnv](https://github.com/GradedJestRisk/linux-training/wiki/Environment-variable#direnv)

## .env files

CI/CD platforms (eg. Heroku) load configuration (eg. port):

- from files named .env
- to environment variables

In order to replicate this locally:

- exclude from versioning: add to `.gitgnore` file

<!-- -->

    .env*
    !.env.example

- create a `.env` file

<!-- -->

    touch .env 

- set variables

<!-- -->

    FOO=bar
    BAR=3

You can document what you expect (commit these files)

- `.env.example`
- `sample.env`

## dotenv

[dotenv](https://github.com/motdotla/dotenv)

List:

- install: `npm install dotenv`
- create local file: `touch .env`
- add a key : `API_PORT=3000`
- import `require('dotenv').config()`
- use it `const port = process.env.API_PORT`

Does not handle previously-set variable yet, see [this issue](https://github.com/motdotla/dotenv/issues/517)

You can extract dotenv import by putting it in the command line.

    node -r dotenv/config index.js

## dotenv-cli

[dotenv-cli](https://github.com/entropitor/dotenv-cli) expose variables in command-line scripts. Useful for CLI, eg mocha


# Test

## mutation

### stryker

List:

- no clean way to exclude console.log mutation yet ([PR here](https://github.com/stryker-mutator/stryker/pull/1810))

[Config file](https://github.com/stryker-mutator/stryker/blob/master/packages/core/README.md#configuration)

## mock http

[](test/double/network.md)

# Collections

## montagejs/collection

Install `npm install collections`

Choose the collection [here](http://www.collectionsjs.com/)
