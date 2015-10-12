## Quick Overview

We often need to implement few cron tasks within Sails application. For this purposes I've built [sails-hook-cron](https://github.com/ghaiklor/sails-hook-cron) package that reads the `config/cron.js` configuration and starts jobs based on configuration.

## Running

You can easily add this feature into your existing application just calling sub-generator:

```shell
yo sails-rest-api:cron # With empty cron jobs
yo sails-rest-api:cron --jobs firstJob,secondJob # With two jobs named accordingly
```

## Configuration

When cron jobs is scaffolded you just need to update `schedule` and `onTick` methods.

```javascript
export default {
  cron: {
    firstJob: {
      schedule: '* * 3 * * *',
      onTick: () => AnySailsService.doSomething
    }
  }
};
```

For more documentation you can refer to [sails-hook-cron](https://github.com/ghaiklor/sails-hook-cron#readme) repository.