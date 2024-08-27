## Objectives
We want to allow for safe and reversible Audiobookshelf database migrations. 

A user should be allowed to install arbitrary versions of Audiobookshelf server on top of arbitrary database versions.

At server startup, if the server detects that the current server version does not match the current database version, it should automatically attempt to migrate the database upwards or downwards to the closest migration:
- if the server version is higher than the database version, it should apply all the the relevant upward migrations up to the server version, in order.
- if the server version is lower than the database version, it should apply all the relevant downward migrations down to the server version, in reverse order.