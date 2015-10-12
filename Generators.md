## Adapters

### Quick Overview

> Adapters expose interfaces, which imply a contract to implement certain functionality. This allows us to guarantee conventional usage patterns across multiple models, developers, apps, and even companies, making app code more maintainable, efficient, and reliable. Adapters are useful for integrating with databases, open APIs, internal/proprietary web services, or even hardware.

At the current moment, Sails has a lot of community adapters so there are no reasons to change or add something.

But, we still hold the folder `api/adapters` if you want to write your own adapter.

### Running

```shell
yo sails-rest-api:adapters
```

## Blueprints

### Quick Overview

Sails has an amazing feature which is called blueprints.

> When you run application with blueprints enabled, the framework inspects your controllers, models, and configuration in order to bind certain routes automatically. These implicit blueprint routes (sometimes called "shadows") allow your app to respond to certain requests without you having to bind those routes manually in your `config/routes.js` file. By default, the blueprint routes point to their corresponding blueprint actions, any of which can be overridden with custom code.

But it has a few bugs, so that we decided to override blueprints and fix them.

### Running

```shell
yo sails-rest-api:blueprints
```

### Blueprints List

#### add

*POST /:model/:id/:attribute/:childId*

Associate one record with the collection attribute of another. If the record being added has a primary key value already, it will just be linked. If it doesn't, a new record will be created, then linked appropriately. In either case, the association is bidirectional.

This blueprint is **not overridden**, but you can do it yourself in `api/blueprints/add.js` (if you need).

Example of API call:

```shell
POST /tickets/12/comments # Create new comment for specified ticket
```

#### create

*POST /:model*

An API call to create and return a single model instance using the specified parameters.

Blueprint was modified in terms of optimisation. We have a clean REST API so that we don't need make a deal with sockets, etc... That's what exactly was removed from default `create` blueprint.

Example of API call:

```shell
POST /tickets # Create new ticket
```

#### destroy

*DELETE /:model/:id*

Destroys the single model instance with the specified `id` from the data adapter for the given model if it exists.

Blueprint was modified exactly as `create`.

Example of API call:

```shell
DELETE /tickets/12 # Remove ticket #12 from database
```

#### find

*GET /:model*

An API call to find and return model instances from the data adapter using the specified criteria.

`find` blueprint contains a lot of fixes.

First of all, it optimises select data from database based on required fields and populates only associations, that you really need to populate. It mixins metadata in the root of a response also, so you know total count of records, criteria, current page, etc...

Examples of API call:

```shell
GET /tickets # Find all the tickets in database
GET /tickets?state=open # Get only open tickets
GET /tickets?state=open&limit=10 # Get 10 open tickets
GET /tickets?state=open&limit=10&page=4 # Get 10 tickets starting from page #4
GET /tickets?state=open&limit=10&page=4&sort=updatedAt # Get 10 tickets starting from page #4 and sorted
GET /tickets?fields=id,title # Get all tickets only with `id` and `title` fields
GET /tickets?fields=id,title&populate=comments # Get all tickets only with `id`, `title` and populated `comments` fields
```

#### findOne

*GET /:model/:id*

An API call to find and return a single model instance from the data adapter using the specified id.

All the modified logic from `find` blueprint applies here too.

Examples of API call:

```shell
GET /tickets/12 # Get ticket #12 from database
GET /tickets/12?fields=id,title # Get ticket #12 only with `id` and `title` fields
GET /tickets/12?fields=id,title&populate=comments # Get ticket #12 only with `id`, `title` and populated `comments` fields
```

#### populate

*GET /:model/:parentId/:relation/:id*

Expand response with populated data from relations in models.

This blueprint is **not overridden**. We are using default blueprint from Sails.

Examples of API call:

```shell
GET /tickets/12/comments # Get all comments that assigned to ticket #12
GET /tickets/12/comments/15 # Get comment #15 that assigned to ticket #12
```

#### remove

*DELETE /:model/:parentId/:collectionAttr/:id*

Removes associated record from collection.

This blueprint is **not overridden**. We are using default blueprint from Sails.

Example of API call:

```shell
DELETE /tickets/12/comments/15 # Remove comment #15 that assigned to ticket #12
```

#### update

*PUT /:model/:id*

An API call to update a model instance with the specified `id`, treating the other unbound parameters as attributes.

Blueprint was modified exactly as `create` and `destroy` blueprints.

Example of API call:

```shell
PUT /tickets/12 # Update ticket #12 with new information
```

### Default blueprints

You still can use default blueprints, if you wish. For that you need to provide option `--use-default` in `sails-rest-api:blueprints` generator.

```shell
yo sails-rest-api:blueprints --use-default
```

## Configuration

### Quick Overview

Sails supports easy maintainable configuration.

> Sails apps can be configured programmatically, by specifying environment variables or command-line arguments, by changing the local or global `.sailsrc` files, or (most commonly) using the boilerplate configuration files conventionally located in the `config/` folder of new projects. The authoritative, merged-together configuration used in your app is available at runtime on the sails global as `sails.config`.

We have a lot of REST APIs built with Sails, so that we know the better configuration than provided by default.

### Running

```shell
yo sails-rest-api:config
yo sails-rest-api:config --help # Prints out all the options that you can provide
```

Here is a little example, how you can generate configuration with PostgreSQL database and credentials to it:

```shell
yo sails-rest-api:config --database-adapter PostgreSQL --database-host db.project.com --database-name db-name --database-username secure --database-password password
```

### Environment Configuration

#### Development

Development environment is running with the following configuration:

```javascript
export default {
  port: 3000,
  log: {
    level: 'silly'
  },
  models: {
    connection: 'disk'
  }
};
```

`disk` connection is provided because of easiest starting with project. You don't need to install other global dependencies like MySQL server or Mongo. It will be enough just clone the project and start it.

#### Production

Production environment is running with the following configuration:

```javascript
export default {
  port: 80,
  log: {
    level: 'info'
  }
};
```

We've chosen 80 port because when you start a project, usually, you don't need use nginx or HAProxy. Without them NodeJS is processing requests more faster.

Only if you need load-balancer or proxy-server, you can change this configuration and update your environment.

#### Test

Test environment is running with the following configuration:

```javascript
export default {
  log: {
    level: 'silent'
  },
  models: {
    connection: 'memory',
    migrate: 'drop'
  }
};
```

We're using memory adapter for fixtures and drop them when tests are running. Following from that, we always have clean database for tests.

### Configuration Files

#### blueprints

Blueprints is configured to work great with REST API routes. Here is the list what've done:

- All controller's actions is automatically binds to GET, POST, PUT and DELETE methods;
- REST methods are automatically binds to `find`, `findOne`, `create`, `update` and `destroy` actions in your controller;
- Prefix `/v1` for all routes;
- Enabled pluralized form, so that model `User` binds to route `/users`;
- Populate is disabled by default in terms of optimisation (until fields will be explicitly set with request);
- Disabled `autoWatch` because we don't need that (stateless API);
- Default limit of records in the response is 20;

#### bootstrap

Bootstrap function is not modified.

#### connections

Connections configuration file was modified with dictionary of all popular adapters. You don't need to remember all the properties for adapters' configuration.

#### cors

CORS allows to you make requests from client-side JavaScript. By default, it's disabled, but you can enable it if you wish.

#### errors

We've added this configuration because we faced the issues with respond detailed message to client. This file is contains custom error codes for API that are available via `sails.config.errors.USER_NOT_FOUND`, for instance.

This configuration file can be expanded with yours error codes and provide consistent error codes to the client.

#### globals

By default, Sails has enabled all the globals. We've changed that and we have following globals now:

- lodash and async is disabled (Sails is using old lodash version and async can be replaced with bluebird/Q);
- sails, services and models is exposed to the global context;

#### hooks

Hooks configuration is simple. We've disabled unused parts of Sails in `.sailsrc` file and test environment:

```javascript
export default {
  hooks: {
    csrf: false,
    grunt: false,
    i18n: false,
    pubsub: false,
    session: false,
    sockets: false,
    views: false
  }
}
```

#### http

HTTP configuration file has a lot of changes. Here is the list:

- Default port is 3000;
- It has `ssl` property now, so that you know where you can configure SSL connection;
- Added `serverOptions` property, if you want to send specific options to `http(s).createServer` method;
- Added `customMiddleware` function that allows to you include specific middleware;
- Added `bodyParser` property where you can override default body parser;
- Added `keepAlive` middleware that keep all connections alive;
- Optimize order of middleware and removed unused;

#### models

Models is also untouched. `migrate` property is set to `alter`.

#### routes

The same applies to routes configuration. All the routes binds automatically thanks to blueprints.

## Controller

### Quick Overview

> Controllers are the principal objects in your Sails application that are responsible for responding to requests from a web browser, mobile application or any other system capable of communicating with a server. They often act as a middleman between your models and views. For many applications, the controllers will contain the bulk of your project’s business logic.

We didn't change anything here, just added few controllers and simplify their scaffolding.

### Running

```shell
yo sails-rest-api:controller Ticket custom,actions,here
yo sails-rest-api:controller --help # Get help and all possible options\arguments
```

### List of predefined Controllers

#### PingController

We've added simple `PingController` so you can test if your Sails application is live.

For scaffold this controller just call generator with `Ping` argument:

```shell
yo sails-rest-api:controller Ping
```

Example of API call:

```shell
GET /v1/ping
```

#### SearchController

Also added `SearchController` that allows to you make full-text searching within your records.

```shell
yo sails-rest-api:controller Search
```

Example of API call:

```shell
GET /v1/search?q=text # Find all models and records where `text` is exists
```

## Cron

### Quick Overview

We often need to implement few cron tasks within Sails application. For this purposes I've built [sails-hook-cron](https://github.com/ghaiklor/sails-hook-cron) package that reads the `config/cron.js` configuration and starts jobs based on configuration.

### Running

You can easily add this feature into your existing application just calling sub-generator:

```shell
yo sails-rest-api:cron # With empty cron jobs
yo sails-rest-api:cron --jobs firstJob,secondJob # With two jobs named accordingly
```

### Configuration

When cron jobs is scaffolded you just need to update `schedule` and `onTick` methods.

```javascript
export default {
  cron: {
    firstJob: {
      schedule: '* * 3 * * *',
      onTick: () => AnySailsService.doSomething
    }
  }
};
```

For more documentation you can refer to [sails-hook-cron](https://github.com/ghaiklor/sails-hook-cron#readme) repository.