## Objectives
We want to allow for safe and reversible ABS database migrations. 

A user should be allowed to install arbitrary versions of ABS server on top of arbitrary database versions.

At server startup, if the server detects that the current server version changed, it should automatically attempt to migrate the database upwards or downwards to the closest migration:
- if the server version is higher than the database version, it should apply all the the relevant upward migrations up to the server version, in order.
- if the server version is lower than the database version, it should apply all the relevant downward migrations down to the server version, in reverse order.

## Design
Some terminilogy:
- ABS server has a _server version_. 
  - The server version is determined by the `version` field in the project's `package.json`
  - Audiobookshelf uses semantic versioning for its versions.
- On server startup, ABS also reads and updates the server version on the database. Let's call this the _database version_
- A _version change_ occurs when the database version is different from the server version
- A _database migration_ is usually some siginificant change to the ABS database schema, but can also involve other significant configuration changes
- A database migration is performed by a running a _migration script_ (usually running various SQL queries on ABS database)
- A _reversible_ database migration has both an upwards and a downwards migration script.
  - an _upwards migration script_ performs the database migration (runs code to perform the required database changes)
  - a _downwards migration script_ reverses the database migration (runs code to reverse the changes made by the upwards migration script)

This design makes the following assumptions:
- Database migrations only occur on version changes
- Every database migration has to be reversible
- Each database migration is associated with a single server version (the one in which it was introduced)
- Each server version may have at most one database migration associated with it
