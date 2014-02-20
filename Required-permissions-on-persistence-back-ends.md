This pages attempts to provide the minimal permissions for the event persistence back-ends provided for NEventStore.
# SQL back-ends #
## MS SQL Server 2008R2 ##
**First-time call to InitializeStorageEngine() method** requires that the connecting user must have at least:
* CONNECT
* ALTER ANY SCHEMA
* CREATE SCHEMA
* CREATE TABLE

on the database used to host the NEventStore tables dbo.Commits and dbo.Snapshots.

**Subsequent calls to a previously intialized NEventStore API** required at least:
* CONNECT to the database
* SELECT on dbo.Commits and dbo.Snapshots
* INSERT on dbo.Commits and dbo.Snapshots
* UPDATE on dbo.Commits and dbo.Snapshots