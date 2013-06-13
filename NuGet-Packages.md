Rather than using NuGet's prerelease functionality, NEventStore uses multiple feeds that represent the stability of the package. Packages are then promoted 'upstream' when they are considered candidates for release.

1. [CI Feed] (https://www.myget.org/F/neventstore-ci/) contains packages that built from the master branch on each commit.
1. [Beta Feed] (https://www.myget.org/F/neventstore-beta/) contains packages that are promoted from the CI feed and are can be considered candidates for release.
1. NuGet.org will contain packages promoted from the Beta feed.

Promoted packages will remain unaltered; there will not be any 'beta' monikers.