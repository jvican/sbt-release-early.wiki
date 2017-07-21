Welcome to the sbt release Wiki! :tada:

This wiki explains the steps to release your Scala projects for the most common
CIs ([Travis](travis), [Drone](drone), ...) and publishers ([Bintray](bintray),
[Sonatype](sonatype), ...). `sbt-release-early` is an opinionated plugin. To get
an idea of the underlying philosophy, read [the philosophy
section](Philosophy.md).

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

A publisher is the underlying infrastructure that publishes your artifacts and
makes them accessible to other users in the Internet. The most common and the
recommended publisher is [Sonatype](sonatype).

1. [How to release with Sonatype](Sonatype.md) \[**RECOMMENDED**\].
1. [How to release with Bintray](Bintray.md).

### Continuous Integration (CIs)

You can use several CIs for your projects. The most common one in the Scala
community is Travis, though there are other great alternatives like Drone for
those that need to run their own infrastructure in powerful machines.

1. [How to release in Drone](Drone.md).
1. [How to release in Travis](Travis.md).

## Credits

This is a Scala Center project, originally created by [jvican](jvican) and that
powers the [Scala Platform](platform.scala-lang.org) sbt plugin. If you find it
useful, give the Center a shout-out in our [official Twitter
account](scalacentertwitter) or let us know in [our Gitter
channel](scalacentergitter).

[sonatype]: http://central.sonatype.org/
[jvican]: https://github.com/jvican
[scalacentertwitter]: https://twitter.com/scala_lang
[gitter]: https://gitter.im/scalacenter/sbt-release-early
[scalacentergitter]: https://gitter.im/scala/center
[newissue]: https://github.com/scalacenter/sbt-release-early/issues/new
[readme]: https://github.com/scalacenter/sbt-release-early/blob/master/README.md
