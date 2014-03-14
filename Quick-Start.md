	var store = Wireup.Init()
		.UsingSqlPersistence("Name Of EventStore ConnectionString In Config File")
			.InitializeStorageEngine()
			.UsingJsonSerialization()
				.Compress()
				.EncryptWith(EncryptionKey)
		.HookIntoPipelineUsing(new[] { new AuthorizationPipelineHook() })
		.UsingAsynchronousDispatchScheduler()
			// Example of NServiceBus dispatcher: https://gist.github.com/1311195
			.DispatchTo(new My_NServiceBus_Or_MassTransit_OrEven_WCF_Adapter_Code())
		.Build();		

	using (store)
	{
		// some business code here
		using (var stream = store.CreateStream(myMessage.CustomerId))
		{
			stream.Add(new EventMessage { Body = myMessage });
			stream.CommitChanges(myMessage.MessageId);
		}
		
		using (var stream = store.OpenStream(myMessage.CustomerId, 0, int.MaxValue))
		{
			foreach (var @event in stream.CommittedEvents)
			{
				// business processing...
			}
		}
	}

For a more complete example, please see [NEventStore.Example](https://github.com/NEventStore/NEventStore-Example).