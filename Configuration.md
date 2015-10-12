## Quick Overview

Sails supports easy maintainable configuration.

> Sails apps can be configured programmatically, by specifying environment variables or command-line arguments, by changing the local or global `.sailsrc` files, or (most commonly) using the boilerplate configuration files conventionally located in the `config/` folder of new projects. The authoritative, merged-together configuration used in your app is available at runtime on the sails global as `sails.config`.

We have a lot of REST APIs built with Sails, so that we know the better configuration than provided by default.

## Running

```shell
yo sails-rest-api:config
yo sails-rest-api:config --help # Prints out all the options that you can provide
```

Here is a little example, how you can generate configuration with PostgreSQL database and credentials to it:

```shell
yo sails-rest-api:config --database-adapter PostgreSQL --database-host db.project.com --database-name db-name --database-username secure --database-password password
```

## Environment Configuration

### Development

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

### Production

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

### Test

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

## Configuration Files

### blueprints

Blueprints is configured to work great with REST API routes. Here is the list what've done:

- All controller's actions is automatically binds to GET, POST, PUT and DELETE methods;
- REST methods are automatically binds to `find`, `findOne`, `create`, `update` and `destroy` actions in your controller;
- Prefix `/v1` for all routes;
- Enabled pluralized form, so that model `User` binds to route `/users`;
- Populate is disabled by default in terms of optimisation (until fields will be explicitly set with request);
- Disabled `autoWatch` because we don't need that (stateless API);
- Default limit of records in the response is 20;

### bootstrap

Bootstrap function is not modified.

### connections

Connections configuration file was modified with dictionary of all popular adapters. You don't need to remember all the properties for adapters' configuration.

### cors

CORS allows to you make requests from client-side JavaScript. By default, it's disabled, but you can enable it if you wish.

### errors

We've added this configuration because we faced the issues with respond detailed message to client. This file is contains custom error codes for API that are available via `sails.config.errors.USER_NOT_FOUND`, for instance.

This configuration file can be expanded with yours error codes and provide consistent error codes to the client.

### globals

By default, Sails has enabled all the globals. We've changed that and we have following globals now:

- lodash and async is disabled (Sails is using old lodash version and async can be replaced with bluebird/Q);
- sails, services and models is exposed to the global context;

### hooks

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

### http

HTTP configuration file has a lot of changes. Here is the list:

- Default port is 3000;
- It has `ssl` property now, so that you know where you can configure SSL connection;
- Added `serverOptions` property, if you want to send specific options to `http(s).createServer` method;
- Added `customMiddleware` function that allows to you include specific middleware;
- Added `bodyParser` property where you can override default body parser;
- Added `keepAlive` middleware that keep all connections alive;
- Optimize order of middleware and removed unused;

### models

Models is also untouched. `migrate` property is set to `alter`.

### routes

The same applies to routes configuration. All the routes binds automatically thanks to blueprints.