# Release process

The release process is semi-automated through GitHub Actions. This describes the basic steps for a project member to perform a release.

## Steps

1. Ensure that the `main` branch is building and that tests are passing (see the `Build` workflow).
2. Update the `<version>` in `pom.xml` to the release version (e.g. `0.0.5`), without a `-SNAPSHOT` suffix, and push the change to `main`.
3. Create and push a tag starting with `v` that matches the version:
   ```shell
   git tag v0.0.5
   git push origin v0.0.5
   ```
4. Pushing the tag triggers the [`release.yml`](.github/workflows/release.yml) workflow, which:
   * checks out the code with full history and sets up Java 21 (Temurin) with Maven caching,
   * runs `./mvnw -ntp clean`,
   * runs `./mvnw -Prelease`, which builds the jar, sources and javadoc jars and deploys them to the local staging directory `target/staging-deploy`,
   * runs `./mvnw jreleaser:deploy`, which signs the staged artifacts and uploads them to Maven Central through the Central Publisher API.
5. Check that the workflow run succeeded and that the artifacts appear on [Maven Central](https://central.sonatype.com/).
6. Bump the `<version>` in `pom.xml` to the next development version.

## Required repository secrets

| Secret                            | Purpose                                         |
|-----------------------------------|-------------------------------------------------|
| `JRELEASER_MAVENCENTRAL_USERNAME` | Maven Central Portal user token username        |
| `JRELEASER_MAVENCENTRAL_TOKEN`    | Maven Central Portal user token password        |
| `GPG_PASSPHRASE`                  | Passphrase of the signing key                   |
| `GPG_SECRET_KEY`                  | Armored GPG secret key used for signing         |
| `GPG_PUBLIC_KEY`                  | Armored GPG public key                          |

`GITHUB_TOKEN` is provided automatically by GitHub Actions.
