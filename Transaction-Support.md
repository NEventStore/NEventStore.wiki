For those storage engines and message systems which support and participate two-phase commits, there now exists the ability to specify a TransactionScopeOption of 'Required'.  Simply indicate this using the following wireup overload:

	var store = Wireup.Init()
		.UsingSqlPersistence("connection-name-here")
                .EnlistInAmbientTransaction();