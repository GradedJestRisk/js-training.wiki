# General

`h` in code refer to `h`api

List:

- [Manning Hapi.js in action (2017 - hapi13) code](https://github.com/mtharrison/hapi.js-in-action)
- install `npm install @hapi/hapi`

# Hello, API

Bootstrap a server with a GET route from
[docs](https://hapi.dev/tutorials/?lang=en_US)

Create a project `npm init --yes`

Install package `npm install @hapi/hapi`

Create index.js
```js
const Hapi = require('@hapi/hapi');

const init = async () => {

    const server = Hapi.server({
        port: 3000,
        host: 'localhost'
    });

    server.route({
        method: 'GET',
        path: '/',
        handler: (request, h) => {

            return 'Hello World!';
        }
    });

    server.events.on('response',  (request) =>{
        console.log(request.info.remoteAddress + ': ' + request.method.toUpperCase() + ' ' + request.path + ' --> ' + request.response.statusCode);
    });

    await server.start();
    console.log('Server running on %s', server.info.uri);
};

process.on('unhandledRejection', (err) => {

    console.log(err);
    process.exit(1);
});

init();
```

Start the server `npm start`

Send a request `curl localhost:3000`

# Hooks

List:

- incoming: onRequest
- outcoming: onPreResponse

Full list [here](https://futurestud.io/downloads/hapi/request-lifecycle)

See also `pre` configuration

# Authentication

To enable access with both authenticated and unauthenticated user.

Step 1 - use `mode: 'optional'`
```js
{
  config: {
    auth: {
      mode: 'optional';
    }
  }
}
```

Step 2 - raise a custom error in your authenticator
```js
    boom.unauthorized(null, 'unauth')
```

[From here](https://github.com/GradedJestRisk/js-training/wiki/hapi)

[Framework test here](https://github.com/hapijs/hapi/blob/b9e341a2b75c3062b20c185caf548dd9cf755c11/test/auth.js#L355)

# Validation

On:

- URL: /foo/8 `validate: { params : {} }`
- query: `validate: { query : {} }`
- payload: `validate: { payload : {} }`

## Joi

[Hapi tutorial](https://hapi.dev/tutorials/en_US/validation)

Everything goes under `$ROUTE/options/validate`.
```js
validate: {
  query: {},
  payload: {},
  headers: {},          
}
```

Add `allowUnknown` if you want keys to be here, but not validated. 
```js
validate: {
  options: {
    allowUnknown: true
  }
}
```
  
### query parameter 

```js
validate: {
    query: Joi.object({
        limit: Joi.number().integer().min(1).max(100).default(10),
    });
}
```

### payload

```js
validate: {
  payload: Joi.object({
    person: {
      name: Joi.string().required(),
    },
    diploma: {
      deliveredOn: Joi.date().required(),
    },
  })
}
```

### headers

```js
{
  validate:
    headers: Joi.object({
      userId: Joi.string().optional(),
    })
}
```

# Routes

# Handle

# Test

# Exception

## boom.js

[4xx errors mapping](https://hapi.dev/family/boom/api/?v=9.0.0#http-4xx-errors) 

You can pass arguments fro hapi to make an detailed response

Sample [here](https://hapi.dev/module/boom/api/?v=9.1.0#boomunauthorizedmessage-scheme-attributes)

# plugins

Implemented
[here](https://github.com/GradedJestRisk/js-training/tree/master/node/network/incoming/hapi)

List:

- display route table on startup:   [blipp](https://github.com/danielb2/blipp)
- add healthckeck route: [hapijs-alive](https://github.com/idoshamun/hapi-alive)
- send error to Sentry:  [hapi-sentry](https://github.com/hydra-newmedia/hapi-sentry)
- monitor:
    - display server metrics on web application  : [hapijs-status-monitor](https://github.com/ziyasal/hapijs-status-monitor)
    - an enhancement (eg. color) over [hapi-pino](https://github.com/felixheck/laabr#laabr-vs-hapi-pino) : [laabr](https://github.com/felixheck/laabr)

## monitoring

### request

Each plugin can subscribe to [hapi events](https://github.com/felixheck/laabr/blob/master/docs/tokens-formats-presets.md#formats),
eg:
- request
- request-error
- response
- uncaught

Event list: 
- [short](https://github.com/felixheck/laabr/blob/master/docs/tokens-formats-presets.md#formats) 
- [full](https://github.com/hapijs/hapi/blob/master/API.md#-serverevents)

### server health

Server usage events (ops) are not emitted by hapi, but [oppsy(deprecated)](https://github.com/hapijs/oppsy), which use basic node libraries: 
- [os](https://nodejs.org/api/os.html) 
- [process](https://nodejs.org/api/process.html)

There is [no suggested candidate](https://github.com/hapijs/good/issues/568], but the only available
plugin is [hapi-k8s-health](https://github.com/radenui/hapi-k8s-health) based on [prometheus](https://prometheus.io/). 

A bare client for node is [prom-client](https://github.com/siimon/prom-client)
