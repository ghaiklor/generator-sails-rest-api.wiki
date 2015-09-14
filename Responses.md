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

We have a few responses with pre-defined HTTP status, code and message already implemented.

+ `res.badRequest(data, config)`
+ `res.created(data, config)`
+ `res.forbidden(data, config)`
+ `res.negotiate(error)`
+ `res.notFound(data, config)`
+ `res.ok(data, config)`
+ `res.serverError(data, config)`
+ `res.unauthorized(data, config)`.

You are able to call each of them from your controller/policy/etc...

### res.badRequest(data, config)

By default `res.badRequest` respond with HTTP status code 400 and following structure:

```json
{
  "code": "E_BAD_REQUEST",
  "message": "The request cannot be fulfilled due to bad syntax",
  "data": {}
}
```

## API

Each response has the following API (except `res.negotiate()`)

### res.negotiate(error)