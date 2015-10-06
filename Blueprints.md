## Quick Overview

Sails has an amazing feature which is called blueprints.

> When you run application with blueprints enabled, the framework inspects your controllers, models, and configuration in order to bind certain routes automatically. These implicit blueprint routes (sometimes called "shadows") allow your app to respond to certain requests without you having to bind those routes manually in your `config/routes.js` file. By default, the blueprint routes point to their corresponding blueprint actions, any of which can be overridden with custom code.

But it has a few bugs, so that we decided to override blueprints with ours and fix them.

## Running

There is 2 ways:

1) You can run it independently:

```shell
yo sails-rest-api:blueprints
```

2) Or, within main sails-rest-api generator:

```shell
yo sails-rest-api
```

*You still can use default blueprints with option `--use-default` in `sails-rest-api:blueprints` generator.*

## Overridden blueprints

### add (POST /:model/:id/:attribute/:childId)

## Default blueprints