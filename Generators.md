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