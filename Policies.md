## Quick Overview

> Policies in Sails are versatile tools for authorization and access control - they let you allow or deny access to your controllers down to a fine level of granularity. For example, if you were building Dropbox, before letting a user upload a file to a folder, you might check that she `isAuthenticated`, then ensure that she `canWrite` (has write permissions on the folder.) Finally, you'd want to check that the folder she's uploading into `hasEnoughSpace`.

We change nothing here, just scaffolding the structure.

## Running

You can run generator in 2 ways.

1) Calling the sub-generator:

```shell
yo sails-rest-api:policies
```

2) Or, calling from the main generator:

```shell
yo sails-rest-api
```