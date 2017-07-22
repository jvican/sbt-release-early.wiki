## Requirements

Please, make sure that you have read the [Requirements
section](https://github.com/scalacenter/sbt-release-early/wiki/Essential:-Requirements) before proceeding.

## Installation [![Maven Central](https://img.shields.io/maven-central/v/ch.epfl.scala/sbt-release-early.svg)](https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22sbt-release-early%22)

The badge right next to the installation header tells you the latest published
version. We always recommend installing stable versions, those that consist of
only one major, minor and patch number.

To use the latest stable plugin version, add the following line to your
`project/plugins.sbt` file:

```scala
// project/plugins.sbt
addSbtPlugin("ch.epfl.scala" % "sbt-release-early" % "1.0.4")
```

If you want to depend on the latest or previous version or a concrete merge
commit, browse all the `sbt-release-early` releases in [this Maven Central
link](https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22sbt-release-early%22).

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
