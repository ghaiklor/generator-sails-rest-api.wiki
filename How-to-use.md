## Blueprints

Sails has default blueprints that binds automatically to REST routes.

All default CRUD routes has been re-implemented in our own blueprints, available under `api/blueprints` folder.

Let's take a look on blueprints list and give a short introduction to it.

+ `add.js` - `POST /:model/:id/:collectionAttribute` - Add record to model's collection;
+ `create.js` - `POST /:model` - Create record in database;
+ `destroy.js` - `DELETE /:model/:id` - Destroy record from database;
+ `find.js` - `GET /:model` - Get records from database based on criteria;
+ `findOne.js` - `GET /:model/:id` - Get one record from database based on record ID;
+ `populate.js` - `GET /:model/:id/relation` - Populate an association;
+ `remove.js` - `DELETE /:model/:id/:collectionAttribute/:id` - Remove record from model's collection;
+ `update.js` - `PUT /:model/:id` - Update record in database;

Blueprints like `create`, `destroy`, `find`, `findOne`, `update` overrides default blueprints, that giving to us more simplified processing of requests and removing unused features from them.

If you want add your own processing, you can override them in `api/blueprints` folder.

## Controllers

TODO

## Models

TODO

## Policies

TODO

### isOurApp.js

File `api/policies/isOurApp.js` contains secret token which you should give to your frontend developers.

So each request which doesn't include `Application-Token` will be rejected.

It's kinda of private API and only allowed users can make requests.

### isAuthenticated.js

TODO

## Responses

Each response in Sails is customized to fit this requirement: response should contains `code`, `message` and `response`.

It's the best workflow for mobile developers, who can assign `code` to their constants in code and see what happens in their request.

```javascript
res.badRequest(data, code, message, root);
res.created(data, code, message, root);
res.forbidden(data, code, message, root);
res.notFound(data, code, message, root);
res.ok(data, code, message, root);
res.serverError(data, code, message, root);
res.unauthorized(data, code, message, root);
```

`data` - this is response object, `code` - status code in response, `message` - custom message with more detailed description and `root` - here you can override root object with your own.

So, for example, you want to return forbidden with custom status and message, you can do this like:

```javascript
res.forbidden(null, "E_CUSTOM_FORBIDDEN", "My custom forbidden", {
    foo: "bar"
});
```

And this code will returns this response:

```json
{
    "code": "E_CUSTOM_FORBIDDEN",
    "message": "My custom forbidden",
    "foo": "bar",
    "response": "{}"
}
```

## Services

Each service has factory class and service which proxies to that factory class.

For example, you want to create JWT token with some payload inside. You can do this in this way:

```javascript
var payload = {
    id: someUserId
};

var jwt = CipherService.create('jwt', payload).hashSync();

console.log(jwt); // Prints out JWT token with payload
```

Each service is done in this way. You just call `.create()` with type of service and options object.

## Swagger Documentation

TODO

## Mocha Tests

TODO