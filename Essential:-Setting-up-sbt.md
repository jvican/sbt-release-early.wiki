## Set up your build to use `sbt-release-early`

### Configure the build

First, [you need to add the plugin to your build](https://github.com/scalacenter/sbt-release-early/wiki/Essential:-Using-the-plugin).

When you're done, you can copy-paste the following settings to your build. It's recommended that
**they are scoped globally**, do not add them to every projects' settings if you don't like trouble.

```scala
inScope(ThisScope.copy(project = Select(Global)))(List(
    licenses := Seq(
      "YOUR_LICENSE" -> url("http://opensource.org/licenses/YOUR_LICENSE")),
    homepage := Some(url(s"https://github.com/$ORG/$PROJECT")),
    scmInfo := Some(
      ScmInfo(url(s"https://github.com/$ORG/$PROJECT"),
              "scm:git:git@github.com:$ORG/$PROJECT.git")),
    developers := List(Developer("$HANDLE", "$NAME", "$EMAIL", url("$YOUR_WEBSITE"))),
    // Necessary to publish for our Drone CI -- read CI setup guides
    pgpPublicRing := file("/keys/.gnupg/pubring.asc"),
    pgpSecretRing := file("/keys/.gnupg/secring.asc"),
    // This is a default, but it's always better to make it explicit
    releaseEarlyWith := BintrayPublisher
))
```

That is the bare minimum you need to have a working sbt build that publishes to your favorite repository.

Before commiting these changes, you [need to set up the CI](How-to-set-up-your-CI.md).
More information is available in all the guides of this wiki, have a look!

#### Defaults

The default configuration consists of keys that need to rarely change. The default `sbt-release-early`:

* Releases on merge.
* Releases on tag and synchronizes to Maven Central.
* Uses your VCS information to fill in package's metadata.
* Configures the version depending on your commit (via `sbt-dynver`).
* Uses Bintray as the underlying publisher (may change since Sonatype is recommended).

If you want to try your setup with a random version locally, you can
define `releaseEarlyEnableLocalReleases := true` in your projects so that local releases are enabled.
This is **not recommended**.

You can change the default publisher to Sonatype by adding the following line to the previous list
(remember, scoped in `Global`):

```scala
releaseEarlyWith := SonatypePublisher
```

For a more advanced configuration, you're welcome to ask in [the Gitter channel](https://github.com/scalacenter/sbt-release-early)
or read the sources, which have been written to be easily hackable and readable.
