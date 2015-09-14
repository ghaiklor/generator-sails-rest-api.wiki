# Responses

## Quick Overview

We have override default Sails responses so they are fit to REST API needs.
Those responses are located under `api/responses` folder so that you can modify them if you need.

Each response respond with following JSON structure, for instance:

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

We have a few responses with pre-defined HTTP status, code and message already implemented.

+ `res.badRequest()` - HTTP status code is 400
+ `res.created()`
+ `res.forbidden()`
+ `res.negotiate()`
+ `res.notFound()`
+ `res.ok()`
+ `res.serverError()`
+ `res.unauthorized()`.

You are able to call each of them from your controller/policy/etc...

### API

Each response has the following API (except `res.negotiate()`)