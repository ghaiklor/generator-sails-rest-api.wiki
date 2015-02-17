## Authorization

By default, generator configures `isOurApp` policy that checks for `Application-Token` in headers.

If this token doesn't exists in headers, then request will be unauthorized. So you must always provide `Application-Token` in headers.

This token you can get from `api/policies/isOurApp.js`.

## Authentication

Here all is simple. I've just added `AuthController.js` with authorization routes which automatically binds to `/v1/auth/signin`, `/v1/auth/signup`, `/v1/auth/facebook` and `/v1/auth/twitter` routes.

Let me describe each route and parameters that you need to send.

### `POST /v1/auth/signin`

Fields `username` and `password`. `username` can be either `username` or `email` from `User` model. Authorization executes within passport local strategy configured in `config/passport.js`.

```json
{
    "username": "ghaiklor@gmail.com",
    "password": "My Awesome Password"
}
```

### `POST /v1/auth/signup`

Simple route where just new `User` model is created and stored in persistent database.

You can send any values declared in `User` model in POST body and it will create model with your data.

```json
{
    "username": "ghaiklor",
    "password": "Generator is awesome",
    "email": "ghaiklor@gmail.com",
    "...": "...and so on..."
}
```

### `POST /v1/auth/facebook`

#### Authorizing user via Facebook

If you want register new user via Facebook, then you should authorize the user on client side and get generated Facebook access token. This access token you must send to this route and then I'll determine if this user exists in database. If yes - sign in, if not exists - sign up.

```json
{
    "access_token": "<Facebook access token>"
}
```

#### Linking Facebook to existing user

If you want link the Facebook profile to registered user, you should send with `access_token` parameter as describe above with `JWT` token in `Authorization` header. So I'll know that this user is already logged in and I should link this account to Facebook profile.

### `POST /v1/auth/twitter`

#### Authorizing user via Twitter

All the same as with Facebook except the parameters names. You must send fields `oauth_token`, `oauth_token_secret` and `user_id` (Twitter user ID).

```json
{
    "oauth_token": "<Twitter oauth_token>",
    "oauth_token_secret": "<Twitter oauth_token_secret>",
    "user_id": "<Twitter User ID>"
}
```

#### Linking Twitter to existing user

The same as with Facebook. Send `oauth_token`, `oauth_token_secret` and `user_id` with `Authorization: JWT <JWT token here>` in headers and you'll link up Twitter account to current logged in user.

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

## Policies

Generator has 2 policies: `isOurApp` and `isAuthenticated`.

`isOurApp` policy checks if request contains `Application-Token` in headers and equals to token in `api/policies/isOurApp` file. If equals then request is coming from our application and we can execute it.

`isAuthenticated` policy is authenticates user via JSON Web Token and if JWT is valid then this user inject into `req` object.

## Responses

Each response in Sails is customized to fit this requirement: response should contains `code`, `message` and `response`.

It's the best workflow for mobile developers, who can assign `code` to their constants in code and see what happens in their request.

Here the list of responses that you can use in your application.

```javascript
res.badRequest(data, code, message, root);
res.created(data, code, message, root);
res.forbidden(data, code, message, root);
res.notFound(data, code, message, root);
res.ok(data, code, message, root);
res.serverError(data, code, message, root);
res.unauthorized(data, code, message, root);
```

+ `data` - this is response object;
+ `code` - status code in response, e.g. "E_BAD_REQUEST";
+ `message` - custom message with more detailed description, e.g. "Your request contains bad syntax";
+ `root` - here you can override root object with your own.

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

If you want to see more detailed description, then better to look into `/api/services` folder.

## Method Overriding

For clients which doesn't support `PUT`, `DELETE`, etc. methods, you can override them in `X-HTTP-Method-Override` header. For example, you need make `PUT /v1/user/:id`. You can do this with method overriding like this `GET /v1/user/:id` and header value `X-HTTP-Method-Override: PUT`.

## Swagger Documentation

TODO

## Mocha Tests

Each file in `/api` folder is covered by Mocha tests.

You can run tests via `npm test` command.