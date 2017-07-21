## Secure releases

When it comes to automating your whole release process, you need to be wary of
not exposing secrets or passwords that evil agents may use against you.

For that, it's important that you take the following precautions:

1. You disable releases and don't expose secrets for pull requests.
1. You only depend on trusted sbt plugins (with final releases, i.e. no SNAPSHOTs).
1. You only release in branches that are write-protected and which only maintainers have access to.
1. Your publish step does as less work as possible (for example, no test execution).
1. Your CI configuration files (like `.travis.yml`) are signed (e.g. no one can modify the environment variables).

The [Travis](How-to-release-in-Travis) and [Drone](How-to-release-in-Drone)
explain how to release software in a secure fashion. If you use a less common
CI, make sure that it provides you a way to:

1. Scope environment variables to concrete pipeline steps.
1. Execute pipeline steps only for concrete events or branches.
1. Sign the configuration files or isolate them from external non-contributor
