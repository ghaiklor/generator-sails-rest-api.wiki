## Quick Overview

Sails has an amazing feature which is called blueprints.

> When you run application with blueprints enabled, the framework inspects your controllers, models, and configuration in order to bind certain routes automatically. These implicit blueprint routes (sometimes called "shadows") allow your app to respond to certain requests without you having to bind those routes manually in your `config/routes.js` file. By default, the blueprint routes point to their corresponding blueprint actions, any of which can be overridden with custom code.

But it has a few bugs, so that we decided to override blueprints and fix them.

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

## Blueprints List

### add

*POST /:model/:id/:attribute/:childId*

Associate one record with the collection attribute of another. If the record being added has a primary key value already, it will just be linked. If it doesn't, a new record will be created, then linked appropriately. In either case, the association is bidirectional.

This blueprint is **not overridden**, but you can do it yourself in `api/blueprints/add.js` (if you need).

Example of API call:

```shell
POST /tickets/12/comments # Create new comment for specified ticket
POST /tickets/12/comments/15 # Update existing comment for specified ticket
```

### create

*POST /:model*

An API call to create and return a single model instance using the specified parameters.

Blueprint was modified in terms of optimisation. We have a clean REST API so that we don't need make a deal with sockets, etc... That's what exactly was removed from default `create` blueprint.

Example of API call:

```shell
POST /tickets # Create new ticket
```

### destroy

*DELETE /:model/:id*

Destroys the single model instance with the specified `id` from the data adapter for the given model if it exists.

Blueprint was modified exactly as `create`.

Example of API call:

```shell
DELETE /tickets/12 # Remove ticket #12 from database
```

### find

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

## Default blueprints

*You still can use default blueprints with option `--use-default` in `sails-rest-api:blueprints` generator.*