# Instructions for AI agents

This repository holds the build configuration files shared by the B3DGS Java projects (Checkstyle rules, license
header, Eclipse profiles), packaged as a JAR of resources and published to Maven Central. Read
[`README.md`](README.md) first: it lists the files and who reads them.

## 0. Language

All repository content is English: code, comments, Javadoc, documentation, commit messages, pull requests, issues,
test data and messages. A request in another language is translated before anything is written.

## 1. Layout

| Path | What it is |
|---|---|
| `src/main/resources/` | the shared files; their names are a contract: `b3dgs-parent` and the Eclipse settings name them |
| `pom.xml` | packaging and publishing of the JAR |
| `README.md` | the list of the files and their use, kept in step with the folder |
| `.github/workflows/ci-cd.yml` | build and Sonar analysis on a pull request and on `main`; deployment on `main` |

## 2. Prohibitions

- Do not rename or remove a file of `src/main/resources/` without updating `README.md` and `b3dgs-parent`.
- A Checkstyle rule added or made stricter fails the build of every project that inherits `b3dgs-parent`: check
  them first (section 4), and write rules for the Checkstyle version the parent declares.
- Never commit secrets or signing keys, and never skip a check to make a build pass.

## 3. Versions

- Every push to `main` deploys the version of `pom.xml`: a `-SNAPSHOT` version goes to the Sonatype Central snapshot
  repository. Removing `-SNAPSHOT` publishes a release to Maven Central: only when the owner asks for it.

## 4. Checks before a commit

Run, and report each command with its result:

| Goal | Command |
|---|---|
| The JAR builds and is installed locally | `mvn -B -q install` |
| A project still passes the rules (after a Checkstyle change) | in a checkout of `b3dgs/lionengine`: `mvn -B -pl lionengine-core -am validate` |

## 5. Commits and pull requests

- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `type(scope): description`, English,
  imperative. Types: `feat`, `fix`, `build`, `ci`, `docs`, `test`, `refactor`, `chore`. An incompatible change adds
  `!` and a `BREAKING CHANGE:` footer.
- One reviewable change per pull request. Pull requests target `main`.
- Merge: once every check of the pull request is green on its head commit, with no conflict and no review comment
  left open, squash-merge it without asking (owner decision of 2026-12-13), then check the run of `main` for the
  merge commit, which deploys the snapshot. Never merge with a red check, and never a pull request you did not open unless asked.

## 6. End of task

Report: the changes, the files added or changed, the commands run and their results, the known limitations, and
the questions left open. Never claim a check was run if it was not.
