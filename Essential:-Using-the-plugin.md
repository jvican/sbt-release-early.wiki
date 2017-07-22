## Requirements

Please, make sure that you have read the [Requirements
section](https://github.com/scalacenter/sbt-release-early/wiki/Essential:-Requirements) before proceeding.


## Installation
[![Maven Central](https://img.shields.io/maven-central/v/ch.epfl.scala/sbt-release-early.svg)](https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22sbt-release-early%22)

A stable version consists of only a major, minor and patch number.  Add the
latest stable version of this library to your project with the following sbt
line:

```scala
// project/plugins.sbt
addSbtPlugin("ch.epfl.scala" % "sbt-release-early" % "1.0.2")
```

Browse all the `sbt-release-early` releases in [this Maven Central link](https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22sbt-release-early%22).

## Dependencies

This plugin relies on the following sbt plugins:

* [`sbt-dynver`](sbtdynver), version `1.3.0`.
* [`sbt-pgp`](sbtpgp), version `1.0.0`.
* [`sbt-bintray`](sbtbintray), version `0.5.0`.

If you already depend on them, remove them from your `plugins.sbt` file.

## How to use it

1. Make sure you fulfill all the [requirements](https://github.com/scalacenter/sbt-release-early/wiki/Essential:-Requirements).
1. Make sure your build and CI are set up.
1. Run `sbt releaseEarly` in your CI.
