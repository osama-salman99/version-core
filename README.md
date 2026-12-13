# version-core

A `/version` endpoint for Spring Boot services, as a library. One class, one endpoint, no configuration:

```
GET /version  ->  {"version":"v129"}   (Cache-Control: no-store)
```

Every service used to carry its own byte-identical copy of this controller. This is that copy, once.

## Why the endpoint exists

Each frontend bakes the build version into its page at build time. The page therefore reports what
the **browser loaded**; this endpoint reports what the **server is running**. When they disagree,
the browser is showing a stale cached build — which looks exactly like "the deploy didn't work"
until you can see both numbers. That is also why the response is `no-store`: a cached `/version`
would agree with the cached page and hide the very mismatch it exists to reveal.

## Using it

Add it as a git submodule and wire it as a Gradle subproject.

```bash
git submodule add https://github.com/<owner>/version-core version-core
```

`settings.gradle`:

```gradle
include ':version-core'
```

`build.gradle`:

```gradle
dependencies {
    implementation project(':version-core')
}
```

Consumers that get version-core **through** another library that vendors it as a nested submodule
must also point Gradle at where it actually sits:

```gradle
include ':version-core'
project(':version-core').projectDir = file('other-library/version-core')
```

Skipping those lines fails the build with `Project with path ':version-core' could not be found`.

## What the consumer still owns

version-core reads the version from the `osmosis-version` classpath resource — it does not create
it, and deliberately ships no copy of its own (a copy inside this jar would land on the consumer's
classpath and could win over the real one). Each service keeps its existing resource file and the
`processResources` rule that fills it in:

```gradle
processResources {
    def osmosisVersion = (project.findProperty('osmosisVersion') ?: 'dev').toString()
    inputs.property('osmosisVersion', osmosisVersion)
    filesMatching(['index.html', 'osmosis-version']) {
        filter(ReplaceTokens, tokens: [OSMOSIS_VERSION: osmosisVersion])
    }
}
```

A build with no `-PosmosisVersion` reports `dev` rather than failing, so services still run locally.

## Migrating a service that has its own copy

Delete the local `VersionController` **in the same commit** that adds version-core. The
auto-configuration backs off only for a bean of its own type; a copy in your own package is a
different type, so both register and Spring fails at startup with an ambiguous mapping for
`GET /version`. That failure is loud and happens in CI, not in production — but it is still a
failure, so do both halves together.

The SSO wall in [auth-core](https://github.com/<owner>/auth-core) already treats `/version`
as public, so a walled service can be polled without a cookie.

## Settings

None. The only input is the `osmosis-version` resource described above; without it the endpoint
answers `dev`.

## Building it

version-core is a library, not a service: there is nothing to start. To build it and run its tests
on its own you need Java 25 (Gradle fetches the rest through the wrapper):

```bash
git clone https://github.com/<owner>/version-core
cd version-core
./gradlew clean build --parallel
```

It is built against Spring Boot 4.2.0.

## Licence

Apache License 2.0, see LICENSE.
