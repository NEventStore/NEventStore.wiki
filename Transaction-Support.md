For those storage engines and message systems which support and participate two-phase commits, there now exists the ability to specify a TransactionScopeOption of 'Required'.  Simply indicate this using the following wireup overload:

    var store = Wireup.Init()
        .UsingSqlPersistence("connection-name-here")
        .EnlistInAmbientTransaction();

**It highly discouraged from using transactions to write to more than one stream at time**
 - It breaks the consistency boundary that a stream represents and indicates poor domain modelling.
 - May result in deadlocks in the SQL engines under load.