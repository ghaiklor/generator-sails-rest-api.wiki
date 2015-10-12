## Quick Overview

> Policies in Sails are versatile tools for authorization and access control - they let you allow or deny access to your controllers down to a fine level of granularity. For example, if you were building Dropbox, before letting a user upload a file to a folder, you might check that she `isAuthenticated`, then ensure that she `canWrite` (has write permissions on the folder.) Finally, you'd want to check that the folder she's uploading into `hasEnoughSpace`.

We change nothing here, just scaffolding the structure.

## Running

```shell
yo sails-rest-api:policy isPolicy
```