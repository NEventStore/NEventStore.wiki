For those storage engines and message systems that support and participate in two-phase commits, there now exists the ability to specify a `TransactionScopeOption` of `Required`.  Simply indicate this using `EnlistInAmbientTransaction` in your `Wireup` chain:-

    var store = Wireup.Init()
        .UsingSqlPersistence("connection-name-here")
        .EnlistInAmbientTransaction();

**It is highly discouraged to use transactions to write to more than one stream at time**
 - It breaks the consistency boundary that a stream represents and indicates poor domain modelling.
 - May result in deadlocks in the SQL engines under load.