## Quick Overview

We have overridden the default Sails responses so they are fit to REST API needs.
Those responses are located in `api/responses` folder so that you can modify them if you need.

Each response will respond with following JSON structure, for instance:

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

This is generic error handler. When you are calling this response at fact it calls appropriate response for given error. Best of all use it in cases when you want to catch the error from database, for instance. A little example of using this response:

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

Each response has the following API (except `res.negotiate()`)

### res.negotiate(error)