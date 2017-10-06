**`sbt-release-early`** is an **opinionated** plugin to **release** Scala software in sbt.
It provides an automatic way to release artifacts on merge and via git tags, and automates all
the necessary steps to make releasing easy.

**Start with** the philosophy and installation section [[right away|Essential:-Installation]].

These docs explain the steps to release your Scala projects for the most common
CIs ([Travis](https://travis-ci.org), [Drone](https://github.com/drone/drone), ...)
and publishers ([Bintray](https://bintray.com), [Sonatype](http://central.sonatype.org/), ...).

## How To guides

### Publishers

A publisher is the underlying infrastructure that publishes your artifacts and
makes them accessible to other users in the Internet.

**Before continuing, read [[How to set up sbt|Essential:-Installation]]**.

Once you're done, check how to publish to a concrete publisher:

1. [How to release with Sonatype](How-to-release-with-Sonatype) \[**RECOMMENDED**\].
1. [How to release with Bintray](How-to-release-with-Bintray).

### Continuous Integration (CIs)

You can use several CIs for your projects. The most common one in the Scala
community is Travis, though there are other great alternatives like Drone for
those that need to run their own infrastructure in powerful machines.

**First, read [[How to set up your CI]]**.

1. [[How to release in Drone (CI)]].
1. [[How to release in Travis (CI)]].

### Ask questions

Do you have any questions about these docs or the plugin?

1. Ask in [our Gitter channel](https://gitter.im/scalacenter/sbt-release-early); or
1. [Open a detailed ticket](https://github.com/scalacenter/sbt-release-early/issues/new).

### Fix the docs

These docs are maintained by the community. If you find a typo, think that a
section lacks detail, or believe that one part of the software is not properly
explained, you're encouraged to fix it yourself and make the experience of
reading the docs better for newcomers. Just click on the **Edit** button as
illustrated in this screenshot:

![Image showing where to edit this wiki](edit-scalacenter-wiki.png)

