The EventStore uses it's own logging abstraction ```NEventStore.Logging.ILog``` which allows you to use the logging provider of your choice.

To set the logging provider simply setup the logging factory:

```NEventStore.Logging.LogFactory.BuildLogger = type => /* return logger */```

For your convenience here is a [Log4Net](Log4NetLogger.cs) and an [NLog](NLogLogger.cs) implementation of ILog that you can drop into your application.