## In a nutshell

Every time you *push a commit* to a branch, `sbt-release-early` will release an
artifact with a version derived from the git metadata (version and distance from
last git tag). For example, `0.3.0+10-4f489199`, where `10` is the distance
and the suffix is the commit hash.

Every time you *push a tag* to a branch, `sbt-release-early` will release an
artifact with that tag version. This feature is usually used to cut final releases,
for example, `v0.1.0`.

## Why this way

`sbt-release-early` takes a distinct approach to releases.

While some projects decide to declare versions in sbt files, `sbt-release-early`
derives the versions of your project from your git tags. This has several benefits:

1. Reproducibility.
2. Tag uniqueness. Git prevents you from trying to release a version twice by mistake.*
3. No need to push commits to bump up the versions of your projects.
4. The tag history shows all the released versions over the time of a project.

These properties reduce the complexity of handling releases significantly.
The repository revision history becomes the ultimate truth and build-related
tasks are easy to set up -- no need to resolve the latest version or scrap
the library version from its sbt build.

\* This assumes you won't ever delete a an already pushed tag. Don't make life more
dangerous that what it already is.

### Version schema

The version lingo is extracted from the [Semantic Versioning document](semver).

This documentation and this plugin assumes that:
* Version numbers are **final** if they **only** consist of a MAJOR, MINOR and PATCH VERSION.
  For example, `1.0.1`, `2.4.98` and `10.1.6` are final releases.
* Any other version number that contains build metadata or qualifiers like `RC`,
  `beta` or `alpha` are considered SNAPSHOTs even if they lack the `-SNAPSHOT`
  suffix. For example, `0.3.0+10-4f489199`, `8.9.1-1f43aa21` or `1.0.0-RC` are snapshots.

Note that the snapshot does not have a precise and commonly accepted definition.
`sbt-release-early`s definition differs from the common understanding of snapshot
versions in the Scala community.

`sbt-release-early` considers the most literal definition of snapshot: it's a release
that mirrors the codebase at a given point of time and whose artifacts could not provide
the same guarantees as final releases. These guarantees are established by library authors.

#### Why not regular `-SNAPSHOT`s?

Snapshots have important shortcomings:

1. They are **not reproducible**: downstream users can get different snapshot releases
depending on the time they resolve/update them.
2. Their **resolution times are slower**: build tools have to check all artifacts in all resolvers to choose
the appropriate version.

The use of snapshots is no longer justified with `sbt-release-early` and sbt plugins like
[sbt-dynver](sbtdynver) that derive automatic versions from git invariants.
`sbt-release-early` keeps your builds **faster and more reproducible**.

[sbtdynver]: https://github.com/dwijnand/sbt-dynver
[semver]: http://semver.org/
