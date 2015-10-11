## Quick Overview

> Controllers are the principal objects in your Sails application that are responsible for responding to requests from a web browser, mobile application or any other system capable of communicating with a server. They often act as a middleman between your models and views. For many applications, the controllers will contain the bulk of your project’s business logic.

We didn't change anything here, just added few controllers and simplify their scaffolding.

## Running

```shell
yo sails-rest-api:controller
yo sails-rest-api:controller --help # Get help and all possible options\arguments
```

Example how to scaffold new controller:

```shell
yo sails-rest-api:controller Ticket custom,actions,separated-with-comma
```

## List of Predefined Controllers

### PingController

We've added simple `PingController` so you can test if you Sails application is live.

Example of API call:

```shell
GET /v1/ping
```

### SearchController

Also added `SearchController` that allows to you make full-text searching within your records.

Example of API call:

```shell
GET /v1/search?q=text # Find all models and records where `text` is exists
```

## Scaffolding Controllers

You can scaffold custom controllers. Just call `sails-rest-api:controllers` generator with `--controllers` option and provide the list of controllers' names (comma-separated).

```shell
yo sails-rest-api:controllers --controllers Ping,Ticket,Comment
```