## Objectives
We want to allow for safe and reversible ABS database migrations. 

A user should be allowed to install arbitrary versions of ABS server on top of arbitrary database versions.

At server startup, if the server detects that the current server version changed, it should automatically attempt to migrate the database upwards or downwards to the closest migration:
- if the server version is higher than the database version, it should apply all the the relevant upward migrations up to the server version, in order.
- if the server version is lower than the database version, it should apply all the relevant downward migrations down to the server version, in reverse order.

## Design
Some terminilogy:
- ABS server has a _**server version**_. 
  - The server version is determined by the `version` field in the project's `package.json`
- On server startup, ABS also reads and updates the server version on the database. Let's call this the _**database version**_
- A _**version change**_ occurs when the database version is different from the server version
- A _**database migration**_ is usually some siginificant change to the ABS database schema, but can also involve other significant configuration changes
- A database migration is performed by a running a _**migration script**_ (a piece of code that usually runs various SQL queries to update the ABS database)
- A _**reversible**_ database migration has both an upwards and a downwards migration script.
  - an _**upwards migration script**_ performs the database migration (runs code to perform the required database changes)
  - a _**downwards migration script**_ reverses the database migration (runs code to reverse the changes made by the upwards migration script)

This design makes the following assumptions:
- ABS uses semantic versioning for its versions.
- Database migrations only occur on version changes
- Every database migration has to be reversible
- Each database migration is associated with a single server version (the one in which it was introduced)
- Each server version may have at most one database migration associated with it

We plan to use [umzug](https://github.com/sequelize/umzug/) to run and keep track of migrations.
- Each migration will be kept as a separate module file under `server/migrations`, and will follow the naming convention <server_version>-<migration_name>.js (e.g. `v2.13.0-unique_series.js`)
- Each migration module will implement and export two functions, 'up' and 'down', implementing the upwards and downwards migration script, as in the example below:
```js
async function up({context: queryInterface}) {
  // Upwards migration script
  ...
}

async function down({context: queryInterface}) {
  // Downward migration script
  ...
}

module.exports = {up, down}
```


