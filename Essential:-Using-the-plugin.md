## Requirements

Please, make sure that you have read the [Requirements
section](https://github.com/scalacenter/sbt-release-early/wiki/Essential:-Requirements) before proceeding.

## Installation [![Maven Central](https://img.shields.io/maven-central/v/ch.epfl.scala/sbt-release-early.svg)](https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22sbt-release-early%22)

A stable version consists of only a major, minor and patch number.  Add the
latest stable version of this library to your project with the following sbt
line:

```scala
// project/plugins.sbt
addSbtPlugin("ch.epfl.scala" % "sbt-release-early" % "1.0.2")
```

Browse all the `sbt-release-early` releases in [this Maven Central link](https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22sbt-release-early%22).
This is our latest published artifact: [![Maven Central](https://img.shields.io/maven-central/v/ch.epfl.scala/sbt-release-early.svg)](https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22sbt-release-early%22).

## Dependencies

This plugin relies on the following sbt plugins:

* [`sbt-dynver`](https://github.com/sbt/sbt-dynver), version `1.3.0`.
* [`sbt-pgp`](https://github.com/sbt/sbt-pgp), version `1.0.0`.
* [`sbt-bintray`](https://github.com/sbt/sbt-bintray), version `0.5.0`.
* [`sbt-sonatype`](https://github.com/sbt/sbt-sonatype), version `1.1`.

If you already depend on them, remove them from your `plugins.sbt` file. The
`addSbtPlugin("ch.epfl.scala" % "sbt-release-early" % "1.0.2")` line will bring
them in automatically.

## How to use it

1. Make sure you fulfill all the [requirements](https://github.com/scalacenter/sbt-release-early/wiki/Essential:-Requirements).
1. Make sure your build and CI are set up.
1. Run `sbt releaseEarly` in your CI.
