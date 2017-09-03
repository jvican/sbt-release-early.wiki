Welcome to the sbt release Wiki! :tada:

`sbt-release-early` is an opinionated plugin to release Scala software in sbt.
If you're not familiar with the underlying philosophy, read [the philosophy
section](https://github.com/scalacenter/sbt-release-early/wiki/Essential:-Philosophy).

This wiki explains the steps to release your Scala projects for the most common
CIs ([Travis](travis), [Drone](drone), ...) and publishers ([Bintray](bintray),
[Sonatype](sonatype), ...). The goal is to provide self-contained instructions
that help beginners and advanced users alike share their software.

The installation steps are explained in the [Installation
section](https://github.com/scalacenter/sbt-release-early/wiki/Essential:-Using-the-plugin).
**Read them before proceeding**.

### Ask questions

Do you have any questions about these docs or the plugin?

1. Ask in [our Gitter channel](gitter); or
1. [Open a detailed ticket](newissue).

### Fix the docs

These docs are maintained by the community. If you find a typo, think that a
section lacks detail, or believe that one part of the software is not properly
explained, you're encouraged to fix it yourself and make the experience of
reading the docs better for newcomers. Just click on the **Edit** button as
illustrated in this screenshot:

![Image showing where to edit this wiki](edit-scalacenter-wiki.png)

## Howto's

### Publishers

A publisher is the underlying infrastructure that publishes your artifacts and
makes them accessible to other users in the Internet. The most common (and our
recommended publisher) is [Sonatype](sonatype).

**First**, read [How to set up sbt](Essential:-Setting-up-sbt.md).

1. [How to release with Sonatype](How-to-release-with-Sonatype) \[**RECOMMENDED**\].
1. [How to release with Bintray](How-to-release-with-Bintray).

### Continuous Integration (CIs)

You can use several CIs for your projects. The most common one in the Scala
community is Travis, though there are other great alternatives like Drone for
those that need to run their own infrastructure in powerful machines.

**First, read [How to set up your CI](How-to-set-up-your-CI.md)**.

1. [How to release in Drone](Drone.md).
1. [How to release in Travis](Travis.md).

[travis]: https://travis-ci.org
[drone]: https://github.com/drone/drone
[bintray]: https://bintray.com
[sonatype]: http://central.sonatype.org/
[gitter]: https://gitter.im/scalacenter/sbt-release-early
[newissue]: https://github.com/scalacenter/sbt-release-early/issues/new
[readme]: https://github.com/scalacenter/sbt-release-early/blob/master/README.md
