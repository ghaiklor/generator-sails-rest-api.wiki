## Quick Overview

What is that, adapters?

> Adapters expose interfaces, which imply a contract to implement certain functionality. This allows us to guarantee conventional usage patterns across multiple models, developers, apps, and even companies, making app code more maintainable, efficient, and reliable. Adapters are useful for integrating with databases, open APIs, internal/proprietary web services, or even hardware.

At the current moment, Sails has a lot of community adapters so there are no reasons to change or add something.

But, we still hold the folder `api/adapters` if you want to write your own adapter.

## Running

There is 2 ways to run the generator.

1) You can run adapters' generator independently:

```shell
yo sails-rest-api:adapters
```

2) It will be run within main sails-rest-api generator:

```shell
yo sails-rest-api
```