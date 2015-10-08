## Quick Overview

> A hook is a Node module that adds functionality to the Sails core. The hook specification defines the requirements a module must meet for Sails to be able to import its code and make the new functionality available. Because they can be saved separately from the core, hooks allow Sails code to be shared between apps and developers without having to modify the framework.

We've implemented only one hook which is called `pluralize-models`. It checks, if Model has assigned Controller (with the same name) then we pluralize route to it. Otherwise it remains the same.

## Running

You can run this generator in 2 ways:

1) Calling the sub-generator:

```shell
yo sails-rest-api:hooks
```

2) Or, from main generator

```shell
yo sails-rest-api
```