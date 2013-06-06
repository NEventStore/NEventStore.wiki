The following persistence tests rely on embedded databases and therefore should work out of the box:
 1. Access
 1. SqlCe
 1. Sqlite

The remaining persistence tests have environmental dependencies on installed database systems. Given that a developer may choose to install these in a virtual machine, as well as CI concerns, we need a way to supply connection strings per-environment to the test runner, and not hard code them in version control. This is achieved through the usage of the environment variables, installed as ```User Variables```:

1. NEventStore.Firebird
1. NEventStore.MongoDB
1. NEventStore.MsSql
1. NEventStore.MySql
1. NEventStore.Oracle
1. NEventStore.PostgreSql
1. NEventStore.RavenDB

###Examples
```
NEventStore.Firebird="DataSource=[host];Database=c:\Firebird\NEventStore.fdb;User=NEventStore;Password=NEventStore;"
NEventStore.MongoDB="mongodb://[host]/NEventStore"
NEventStore.MsSql="Server=[host];Network Library=DBMSSOCN;Database=NEventStore;User Id=NEventStore;Password=NEventStore;"
NEventStore.MySql="Server=[host];Database=NEventStore;Uid=NEventStore;Pwd=NEventStore;AutoEnlist=false;"
NEventStore.Oracle="Data Source=[host]:1521/XE;User Id=system;Password=NEventStore;Persist Security Info=True;"
NEventStore.PostgreSql="Server=[host];Database=NEventStore;Uid=NEventStore;Pwd=NEventStore;Enlist=false;"
NEventStore.RavenDB="Url=http://[host]:8080;Database=NEventStore"
```
**Important**: The connection string in the environment variable MUST BE surrounded by double quotes ("")

###Tips
1. Use [Rapid Environment Editor](http://www.rapidee.com/).
1. Modifying an environment variable may require a restart of Visual Studio for a test to pick it up, if you are using the integrated or R# test runner.
