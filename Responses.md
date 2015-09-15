## Quick Overview

We have overridden the default Sails responses so they are fit to REST API needs.
These responses are located in `api/responses` folder so that you can modify them if you need.

Each response responds with the following JSON structure:

```json
{
  "code": "OK",
  "message": "Operation is successfully executed",
  "data": [{}, {}, {}]
}
```

+ `code` contains constant that identify status of the response. For instance `OK` or `E_BAD_REQUEST`;
+ `message` contains detailed message what exactly was happened on the server;
+ `data` contains result of the response, for instance array of records;

## Ready-2-Use Responses

We have a few responses already implemented with predefined HTTP status, code and message.
This list of the responses contains the following: **badRequest**, **created**, **forbidden**, **negotiate**, **notFound**, **ok**, **serverError**, **unauthorized**.

You are able to call each of them from your controller/policy/etc with calling it from `res` variable. For instance, `res.badRequest()` or `res.ok()`.

### badRequest

By default **badRequest** respond with HTTP status code 400 and following structure:

```json
{
  "code": "E_BAD_REQUEST",
  "message": "The request cannot be fulfilled due to bad syntax",
  "data": {}
}
```

### created

By default **created** respond with HTTP status code 201 and following structure:

```json
{
  "code": "CREATED",
  "message": "The request has been fulfilled and resulted in a new resource being created",
  "data": "<RESOURCE>"
}
```

### forbidden

By default **forbidden** respond with HTTP status code 403 and following structure:

```json
{
  "code": "E_FORBIDDEN",
  "message": "User not authorized to perform the operation",
  "data": {}
}
```

### negotiate

This is generic error handler. When you are calling this response at fact it calls appropriate response for given error. Best of all use it in cases when you want to catch the error from the database, for instance. A little example of using this response:

```javascript
User.find().then(res.ok).catch(res.negotiate);
```

### notFound

By default **notFound** respond with HTTP status code 404 and following structure:

```json
{
  "code": "E_NOT_FOUND",
  "message": "The requested resource could not be found but may be available again in the future",
  "data": {}
}
```

### ok

By default **ok** respond with HTTP status code 200 and following structure:

```json
{
  "code": "OK",
  "message": "Operation is successfully executed",
  "data": "<RESPONSE>"
}
```

### serverError

By default **serverError** respond with HTTP status code 500 and following structure:

```json
{
  "code": "E_INTERNAL_SERVER_ERROR",
  "message": "Something bad happened on the server",
  "data": {}
}
```

### unauthorized

By default **unauthorized** respond with HTTP status code 401 and following structure:

```json
{
  "code": "E_UNAUTHORIZED",
  "message": "Missing or invalid authentication token",
  "data": {}
}
```

## API

Each of the responses has the following API (except **negotiate**):

`data` - {Array|String|Object} Data that you want to send to `data` in the response;

`config` - {Object} Configuration object for overriding `code`, `message` and `root` in the response;
  + `config.code` - {String} Custom `code` in the response;
  + `config.message` - {String} Custom `message` in the response;
  + `config.root` - {Object} This param can assign more fields to the root of the response;

**negotiate** has a little different API. It have only one argument `error`:

`error` - {Object} Object that will be parsed via response.
  + `error.code` - {String} Custom `code` in the response;
  + `error.message` - {String} Custom `message` in the response;
  + `error.root` - {Object} This param can assign more fields to the root of the response;
  + `error.status` - {Number} HTTP status that need to respond;

## Examples

### Respond with a data and catch error

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    User
      .find()
      .then(res.ok)
      .catch(res.negotiate);
  }
};
```

### Respond with a custom message

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    User
      .find()
      .then(function(users) {
        return [users, {code: 'CUSTOM_CODE', message: 'CUSTOM_MESSAGE'}];
      })
      .spread(res.ok)
      .catch(res.negotiate);
  }
};
```

### Call the response directly

```javascript
// api/controllers/AnyController.js
module.exports = {
  index: function(req, res) {
    var myData = {};

    res.badRequest(myData, {code: 'CODE', message: 'MESSAGE'});
  }
};
```