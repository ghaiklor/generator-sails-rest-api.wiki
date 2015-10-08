## Quick Overview

We often need to implement few cron tasks within Sails application. For this purposes I've built `sails-hook-cron` package that reads the `config/cron.js` configuration and starts jobs based on configuration.


## Running

You can easily add this feature into your existing application just calling sub-generator:

```shell
yo sails-rest-api:cron
```

Or, answer the question in main generator

```shell
yo sails-rest-api
```

## Configuration

For more documentation you can refer to [sails-hook-cron](https://github.com/ghaiklor/sails-hook-cron) repository.