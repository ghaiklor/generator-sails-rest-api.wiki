## Quick Overview

Sails supports easy maintainable configuration.

> Sails apps can be configured programmatically, by specifying environment variables or command-line arguments, by changing the local or global `.sailsrc` files, or (most commonly) using the boilerplate configuration files conventionally located in the `config/` folder of new projects. The authoritative, merged-together configuration used in your app is available at runtime on the sails global as `sails.config`.

We have a lot of REST APIs built with Sails, so that we know the better configuration than provided by default.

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

### connections

### cors

### cron

### errors

### globals

### http

### log

### models

### policies

### routes