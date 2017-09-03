## Set up your build to use `sbt-release-early`

### Configure the build

First, [you need to add the plugin to your build](Essential:-Using-the-plugin.md).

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
    developers := List(Developer("$HANDLE", "$NAME", "$EMAIL", "$YOUR_WEBSITE")),
    // Necessary to publish for our Drone CI -- read CI setup guides
    pgpPublicRing := file("/keys/.gnupg/pubring.asc"),
    pgpSecretRing := file("/keys/.gnupg/secring.asc"),
    // This is a default, but it's always better to make it explicit
    releaseEarlyWith := BintrayPublisher
))
```

That is the bare minimum you need to have a working sbt build that publishes to your favorite repository.

#### Defaults

The default configuration consists of keys that need to rarely change. The default `sbt-release-early`:

* Uses Bintray as the underlying publisher. This may change in the future since Sonatype is recommended.
* 

The defaults of the build are
By default, it will publish to Bintray, though you can change it to publish to Sonatype by adding
the following line to the previous list:

```scala
releaseEarlyWith := SonatypePublisher
```

Before commiting these changes, you [need to set up the CI](How-to-set-up-your-CI.md).
More information is available in all the guides of this wiki, have a look!
