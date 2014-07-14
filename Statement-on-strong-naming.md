NEventStore is not currently signed with a strong name and it never will be.

The topic of strong naming in .NET OSS has been fully debated elsewhere so arguments for and against are not going to be rehashed here.

The fact that the upcoming AspNet vNext / CoreCLR from Microsoft doesn't support nor use strong naming means that strong naming is effectively dead for server side .NET development.

If you really require strong naming, NEventStore is available with a very permissive licence so you are free to sign your own clone / fork.