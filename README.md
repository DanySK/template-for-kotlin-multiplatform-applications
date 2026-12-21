# A template for Kotlin Multiplatform applications

A ready-to-use template for Kotlin Multiplatform **applications**:
the build produces runnable executables for every platform.
It targets JVM, Android, JavaScript (browser and Node.js), and Kotlin/Native
on Linux, Windows, macOS, iOS, watchOS, and tvOS.
Quality assurance, versioning, releases, and publication on Maven Central are already set up.

> [!NOTE]
> This template is meant for **applications**.
> If you are writing a **library**, use
> [template-for-kotlin-multiplatform-projects](https://github.com/DanySK/template-for-kotlin-multiplatform-projects)
> instead.

## Features

* **Multiplatform targets**: JVM, Android, JS (IR, browser and Node.js), and native executables
  for Linux, Windows (MinGW), macOS, iOS, watchOS, and tvOS
* **Automatic QA** via [gradle-kotlin-qa](https://github.com/DanySK/gradle-kotlin-qa)
  (ktlint, detekt), with all compiler warnings treated as errors
* **Multiplatform testing** with `kotlin-test`, run on every target
* **Automatic versioning** from git tags via
  [git-sensitive-semantic-versioning](https://github.com/DanySK/git-sensitive-semantic-versioning-gradle-plugin)
* **Automatic releases** with [semantic-release](https://semantic-release.gitbook.io/)
  driven by [Conventional Commits](https://www.conventionalcommits.org/),
  enforced locally by a git `commit-msg` hook
* **Automatic publication** on Maven Central and GitHub Packages via
  [publish-on-central](https://github.com/DanySK/publish-on-central)
* **API documentation** with [Dokka](https://github.com/Kotlin/dokka)
* **CI/CD on GitHub Actions** on Linux, macOS, and Windows
* **Dependency updates** with [Renovate](https://docs.renovatebot.com/)
  and automatic merging with [Mergify](https://mergify.com/)

## Prerequisites

* **JDK 21** or newer, needed to run Gradle.
  The toolchain is provisioned automatically through the Foojay resolver if it is missing.
* **Android SDK**, with its licenses accepted (see below).
  Missing SDK packages (platforms, build tools) are downloaded automatically during the build.
* **Node.js** is only needed if you want to run the release process locally.

### Configuring the Android SDK

The Android Gradle Plugin looks for the SDK first in `local.properties`,
then in the `ANDROID_HOME` environment variable.
Some systems set `ANDROID_HOME` system-wide (e.g., a distribution-packaged SDK under `/opt`),
and that SDK may be incomplete, read-only, or have unaccepted licenses.
To be sure the build uses *your* SDK, create a `local.properties` file from the provided example:

```bash
cp local.properties.example local.properties
```

then edit `sdk.dir` to point to your Android SDK installation, for instance:

```properties
sdk.dir=/home/<your-user>/android-sdk
```

Typical locations are `~/Android/Sdk` on Linux, `~/Library/Android/sdk` on macOS,
and `%LOCALAPPDATA%\Android\Sdk` on Windows (use `/` or `\\` as separator in the file).
`local.properties` is machine-specific and git-ignored: never commit it.

If the build fails with *"some licences have not been accepted"*, accept them with:

```bash
<sdk.dir>/cmdline-tools/latest/bin/sdkmanager --licenses
```

After changing the SDK location, stop running Gradle daemons with `./gradlew --stop`.

## Building

```bash
./gradlew build
```

builds every target supported by the current OS and runs tests and QA checks.

Kotlin/Native targets can only be compiled on some hosts, so the build enables them by host:

| Host OS | Native targets built                         |
|---------|----------------------------------------------|
| Linux   | `linuxX64`, `linuxArm64`                     |
| Windows | `mingwX64`                                   |
| macOS   | all Apple targets (macOS, iOS, watchOS, tvOS) |

The CI runs on all three operating systems, so every target is built and tested.

Some useful tasks:

| Task                                         | What it does                          |
|----------------------------------------------|---------------------------------------|
| `./gradlew allTests`                         | Run the tests on all enabled targets  |
| `./gradlew jvmTest`                          | Run the tests on the JVM only         |
| `./gradlew check`                            | Run tests and QA                      |
| `./gradlew runDebugExecutableLinuxX64`       | Run the native executable (Linux)     |
| `./gradlew jvmRun`                           | Run the program on the JVM            |
| `./gradlew jsNodeDevelopmentRun`             | Run the program on Node.js            |
| `./gradlew dokkaGeneratePublicationHtml`     | Generate the API documentation        |
| `./gradlew <task> taskTree`                  | Show the dependency tree of a task    |

## Using this template

1. Create a new repository with GitHub's **Use this template** button.
2. Customize the project:
   * `rootProject.name` in `settings.gradle.kts`;
   * `group`, the `publishOnCentral` block (`repoOwner`, project name, description,
     GitHub Packages repository URL and user), and the POM `developers` in `build.gradle.kts`;
   * the `org.danilopianini` package in `src/` and the native `entryPoint` in `build.gradle.kts`;
   * the Android `compileSdk` and `minSdk` in `gradle/libs.versions.toml`;
   * this README and `CHANGELOG.md`.
3. Configure the repository secrets used by the CI (see below).
4. Enable [Renovate](https://github.com/apps/renovate) and [Mergify](https://github.com/apps/mergify)
   on the repository, if you want automatic dependency updates.

### Required secrets

| Secret                    | Purpose                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| `MAVEN_CENTRAL_USERNAME`  | Maven Central Portal user token name                                    |
| `MAVEN_CENTRAL_PASSWORD`  | Maven Central Portal user token password                                |
| `SIGNING_KEY`             | ASCII-armored GPG private key used to sign artifacts                    |
| `SIGNING_PASSWORD`        | Password of the GPG key                                                 |
| `DEPLOYMENT_TOKEN`        | GitHub token allowed to push release commits and tags                   |
| `CODECOV_TOKEN`           | [Codecov](https://codecov.io/) upload token (optional)                  |

Without secrets (e.g., in forks), the CI still builds and tests, but does not publish.

## Releasing

Releases are fully automatic: do not tag or bump versions by hand.
On every push to the default branch, after the build succeeds on all operating systems,
semantic-release reads the Conventional Commits since the last release, decides the new version,
updates `CHANGELOG.md`, creates the GitHub release and tag,
and publishes the artifacts on Maven Central.

Commit messages must follow Conventional Commits
(`feat: ...`, `fix: ...`, `chore(deps): ...`, etc.):
`feat` triggers a minor release, `fix` a patch release,
and a `BREAKING CHANGE` footer a major one.
A `commit-msg` hook rejecting non-conforming messages is installed when Gradle first runs.

Branches whose name contains `gradle`, `kotlin`, `publish`, `release`, or `deploy`
run the publication tasks for real during the build,
so that publishing problems surface before merging.
On other branches, the publication tasks run with `--dry-run`.
