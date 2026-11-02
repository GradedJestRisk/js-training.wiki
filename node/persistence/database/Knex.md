# Knex

## Scope

SQL Domain Specific Language (aka, fluent SQL, aka query builder) in js for:
  - DDL
  - DML

Database (schema) versioning.

Dataset handling (aka "seeding").

Note than SQL is already a DSL and a [functional](https://www.youtube.com/watch?v=mRwHZTNGdoY) language. Now, consider the use-case of any query-builder is to plug it with an ORM (Bookshelf, Knex-ORM..) that will generate queries. Otherwise, for more convenience and safety than using directly node-postgres, use [slonik](https://github.com/gajus/slonik). More on this [here](https://medium.com/@gajus/stop-using-knex-js-and-earn-30-bf410349856c).

Links:
- [Cheatsheet](https://devhints.io/knex)
- run raw query, one-liner, from REPL:
  `node -e "( async() => { await require('./knex/knex').raw('CALL removeUser(2)') })();"`

## Setup

From [here](https://gist.github.com/NigelEarle/80150ff1c50031e59b872baf0e474977):

- install your db driver dependency: `npm install DATABASE_DRIVER_PACKAGE`
- install dependency: `npm install knex`
- create directories

```shell
mkdir knex
mkdir knex/migrations
mkdir knex/seeds
```

- create configuration file (aka initialization object): `npx knex init`
- update it `vi knexfile.js` it to use directories and db connections

```js
module.exports = {

  development: {
    client: 'postgresql',
    connection: {
      database: $DATABASE_NAME,
      port:     $DATABASE_PORT,
      user:     $DATABASE_USER_NAME,
      password: $DATABASE_USER_PASSSORD,
    },
    pool: {
      min: 2,
      max: 10
    },
    migrations: {
      tableName: 'knex_migrations',
      directory: './knex/migrations',
    },
    seeds: {
      directory: './knex/seeds',
    },
  }

};
```
- note: you shouldn't store such credentials in source code, except for training purpose, see [12-factor app](https://12factor.net/config)
- make bootstrap `touch knex/knex.js`

```js
const environment = process.env.ENVIRONMENT || 'development'
const config = require('../knexfile.js')[environment];
module.exports = require('knex')(config);
```

- test connexion by creating a simple `query.js`

```js
const knex = require('./knex/knex.js');
knex.raw('SELECT current_database() AS "databaseName"' ).then((status) => {
    console.log('Successfully connected to ' + status.rows[0].databaseName);
});
```
- execute: `node query.js`

## Migration

[Migrations](https://en.wikipedia.org/wiki/Schema_migration) are 

To configure migration in `knexfile.js`, review this [API](https://knexjs.org/guide/migrations.html#migration-api).

```js
const configuration = {
  migrations: {
    directory: './migrations/',
    tableName: 'knex_migrations',
  }
}  
```

To fine-tune migration, consider adding [knex-migrate](https://github.com/sheerun/knex-migrate)



### Create

Execute `npx knex migrate:make <MIGRATION_NAME>`

Then update corresponding file in knex/migrations
```js
const tableName = 'recipe';
exports.up = function(knex) {
    return knex.schema.createTable(tableName, table => {
        table.string('name')
    });
};

exports.down = function(knex) {
    return knex.schema.dropTable(tableName);
};
```

All operators [here](https://knexjs.org/guide/schema-builder.html).

### Execute

You can run the migration as many times as you like, it\'ll run it once (it checks knex_migrations beforehand) 

`npx knex migrate:latest`

If any error occurs, causing migration not to be applied, after fix, you may have to mark this migration as not having been executed, eg.

`DELETE FROM knex_migrations`

### Rollback

`npx knex migrate:rollback`

### PostgreSQL-specific

#### schema

The `schema` property does not refer to PostgreSQL schema, but to knex `schema` builder.
```js
await knex.schema.dropTableIfExists('personne');
```

Use `withSchema($SCHEMA_NAME)` function call chaining to achieve schema operations.
```js
  await knex.schema.withSchema('rnipp').dropTableIfExists('person');
```


## Seed

### Create

Execute `npx knex seed:make <SEED_NAME>`

Then update corresponding file in knex/seed

```js
    exports.seed = function(knex, Promise) {
      return knex('recipe').del()
      .then(function () {
        // Inserts seed entries
        return knex('recipe').insert([
          {
            name: 'chicken-sofrito'
          },
          {
            name: 'saag-feta'
          }
        ]);
      });
    };
```


### Execute

You can run the seed as many times as you like, it\'ll replace the data

`npx knex seed:run`

## Query Builder

[API](http://knexjs.org/#Builder)

### DQL - Select

To issue a `SELECT * FROM books`.
```js
knex.select().from('books');
```

If you're not bound to SQL keywords.
``` js
knex.select().table('books');
knex('books');
```

To issue a `SELECT id, name FROM books`.
```js
knex.select('id','name').from('books');
```

### DML


### Truncate

To issue a `TRUNCATE books`.
```js
await knex.table('book').truncate();
```

### raw SQL

`knex.raw(QUERY)`

### result

`SELECT` returns a result, but you can ask `DML` to do the same with `returning`.
If you delegate identifier creation to database, you can get its value.
```js
knex.table('books').returning('id').insert({ title: 'Slaughterhouse Five' });
```

If you expect several records
```js
const users = await knex.select('name').table('user').where({ identifier });
```
It will return an array of objects, or an empty array if no rows match.

If you expect a single record, chain `first()`
```js
const user = await knex.select('name').table('user').where({ identifier }).first();
```
It will return an object, or `undefined` if no rows match.


### PostgreSQL-specific

#### Schema

Use `withSchema` prefix.
```js
await knex.withSchema('referential').table('person').truncate();
```

Not to be confused with `schema` DDL
```js
await knex.schema.createTable('person', (table) => {
  table.string('name');
});
```

#### WITH

```js
knex.with('with_alias', knex.raw('select * from "books" where "author" = ?', 'Test')).select('*').from('with_alias')
```

## Debug

Using knexfile.js: add `debug = true`

```js
    development: {
      client: (..),
      connection: (..),
      debug: true
    }
```

Listening on events : 

`knex.on('query', console.log)`


Using an environment variable: `DEBUG`:
  - get everything: `DEBUG=knex:* npm start`, you\'ll get

```terminaloutput
knex:client acquired connection from pool: __knexUid1 +0ms
knex:query select "name", "serving" from "recipe" undefined +0ms
knex:bindings [] undefined +0ms
knex:client releasing connection to pool: __knexUid1 +5ms
```
- - get query in plain SQL only : query `DEBUG=knex:query npm start`
  - get bindings (parameter values) only: bindings
    `DEBUG=knex:bindings npm start`
  - get transaction only: tx `DEBUG=knex:tx npm start`


On a single query, invoking `.debug(true)` method:
  `await knex('user').insert([user]).debug(true);`

You can log query execution time manually [listening on events](https://spin.atomicobject.com/2017/03/27/timing-queries-knexjs-nodejs/)

## Correlate

[module](https://google.github.io/sqlcommenter/node/knex/)

## Postgresql twists

### Types

#### Date 

PostgreSQL date type does not include the time, only the calendar portion (YYYY-MM-DD).
This save place, but is a hassle because knex returns a Date object, which definitively include the time.
Timezone get in the way and you end up with messed dates.

2 solutions:
- handle date as string (ouch)
- set the timezone manually

[Reference](https://github.com/knex/knex/issues/6170)