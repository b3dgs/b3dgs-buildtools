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
| `.github/workflows/merge-agent-pr.yml` | the merge of the pull requests of the agents (section 5) |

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

The convention of lionengine: commit messages and pull request titles follow [Conventional Commits
1.0.0](https://www.conventionalcommits.org/en/v1.0.0/), `<type>(<scope>): <description>`. A pull request is
squash-merged, so its title becomes the commit message of the default branch.

- Type: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build` (Maven, dependencies), `ci` (workflows), `chore`
  (anything else that changes no behavior) or `revert` (the body names the commit).
- Scope, optional: `checkstyle`, `eclipse`, `license` or `agents`; none for several.
- Description: English, imperative, lower case first letter, no final period, 72 characters at most for the whole
  line.
- An incompatible change (a file name or a stricter rule) takes `!` before the colon and a footer `BREAKING CHANGE:
  <what changes and how to migrate>`.
- One commit, one type, signed. Never mix a functional change and a mass reformatting.
- One branch from `origin/main` and one pull request into `main`, one reviewable change.
- Merge: [merge-agent-pr.yml](.github/workflows/merge-agent-pr.yml) squash-merges the pull request of an agent by
  itself once `CI/CD` passed and no other check is red (never one of someone else, of a fork or a draft), then starts
  the workflows of `main`, since a push of the workflow token starts none: that run deploys the version of `pom.xml`.
  So open a pull request ready for review only when it may land, and as a draft while it must wait or a review comment
  is left open.
- See it merged, then check the `CI/CD` run of `main` for the merge commit. When the workflow could not merge although
  every check is green (a draft made ready after its checks), squash-merge it without asking. Never merge with a red
  check, and never a pull request you did not open unless asked.

## 6. End of task

Report: the changes, the files added or changed, the commands run and their results, the known limitations, and
the questions left open. Never claim a check was run if it was not.

## 7. Working method

- Read the files a task concerns before proposing a change, and implement only the requested scope. Search before
  reading, never read a whole log: send it to a file and look for the failing lines.
- Do not invent a behavior, a public API or a dependency. Ask when a point is undefined; when nobody can answer, take
  the choice that is easy to undo and state it in the report.
- A change that another project inherits is checked on that project first (section 4).
- A build that compiles is not a proof that it works. Never use a skip flag to make a change pass.
- A document states the present, without a date or an account of what was done: git keeps the history. Documents that
  disagree, with each other or with a tested behavior, are a defect: fix it in the same pull request or report it.
- When branches of several sessions target `main` at once, they land one at a time: a finished branch says that it is
  ready, names the shared files it touches and holds its pull request until the coordinator (the owner, or the session
  that started the others) gives it the turn. It then merges `main` in once, runs the checks once, lands and says so.
  A job without a runner does not hold the queue: another branch goes first.
