Welcome! :tada:

As explained in the [README](readme), the goal of this Scala Center plugin is to
make releasing easier with sbt.

This wiki explains the steps to release your Scala projects for the most common
CIs ([Travis](travis), [Drone](drone), etc) and publishers ([Bintray](bintray),
[Sonatype](sonatype)).

These docs are maintained by the community. If you find a typo, think that a
section lacks detail, or believe that one part of the software is not properly
explained, you're encouraged to fix it yourself and make the experience of
reading the docs better for newcomers. Just click on the **Edit** button as
illustrated in this screenshot:

![Image showing where to edit this wiki](edit-scalacenter-wiki.png)

Do you have any questions about these docs or the plugin?

1. Ask in [our Gitter channel](gitter); or
1. [Open a detailed ticket](newissue).

## Howto's

### Publishers

1. [How to release with Sonatype](Sonatype.md) \[**RECOMMENDED**\].
1. [How to release with Bintray](Bintray.md).

### CIs

1. [How to release in Drone](Drone.md).
1. [How to release in Travis](Travis.md).

## Credits

This is a Scala Center project, originally created by [jvican](jvican). If you
find it useful, give the Center a shout-out in our [official Twitter
account](scalacentertwitter) or let us know in [our Gitter
channel](scalacentergitter).

[jvican]: https://github.com/jvican
[scalacentertwitter]: https://twitter.com/scala_lang
[gitter]: https://gitter.im/scalacenter/sbt-release-early
[scalacentergitter]: https://gitter.im/scala/center
[newissue]: https://github.com/scalacenter/sbt-release-early/issues/new
[readme]: https://github.com/scalacenter/sbt-release-early/blob/master/README.md
