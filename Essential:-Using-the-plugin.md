## Requirements

Please, make sure that you have read the [Requirements
section](https://github.com/scalacenter/sbt-release-early/wiki/Essential:-Requirements) before proceeding.

## Installation

### Stable release

To find out what's the last available stable release, [check the tag releases in this repository](https://github.com/scalacenter/sbt-release-early/releases).
The reason why we don't link to a Maven Central badge is because it does not correctly display the
latest published version.

To add the plugin to your build, add the following line to your `plugins.sbt` file:

```scala
// defined in project/plugins.sbt
addSbtPlugin("ch.epfl.scala" % "sbt-release-early" % "1.1.0")
```

### Latest on-merge release

We always recommend installing stable versions, those that consist of only one major, minor and
patch number. If you depend on a released on merge tag (like `1.1.0+7-3cf6b877`), you have no
binary or source compatibility guarantee (though we are careful not to break anything).

[These are](https://search.maven.org/#search|ga|1|a:"sbt-release-early") the last published versions to Maven Central.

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
