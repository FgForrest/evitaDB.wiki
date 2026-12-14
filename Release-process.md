Checklist for cutting a new minor release (`YYYY.N.0`) from `dev`. A patch release of an existing line only needs a
PR into its `release_YYYY-N` branch; CI does the rest. Skills mentioned below are project skills of Claude Code, run
from the repository root.

## 1. Before the release PR

- [ ] **Milestone:** every open issue is fixed or moved to the next milestone. Set a realistic due date.
- [ ] **Sync `master` into `dev`.** Hotfixes of the previous line reach `master` through their `release_*` PRs. If
  `git rev-list --count origin/dev..origin/master` is not zero, check that every master-only commit is in `dev` (most
  are cherry-picks: `git cherry -v origin/dev origin/master`, then match the subjects in `git log origin/dev`), and
  merge `master` into `dev` before the release PR. Otherwise the release PR does not merge cleanly.
- [ ] **Dependencies:** consolidate open Dependabot PRs (`/consolidate-version-bumps`) and review open Dependabot
  alerts. `mvn versions:display-dependency-updates` is informational.
- [ ] **PGP signatures of dependencies:** `./tools/verify-pgp-keys.sh --check`. `/release-pr` and CI Master run it
  too, and a failure there stops the release.
- [ ] **Kryo persistence compatibility:** the `kryo-bwc-audit` skill, against the previous `release_*` branch.
- [ ] **Data compatibility:** the dataset of the previous release is in `https://evitadb.io/download/test/` and listed
  in `EvitaBackwardCompatibilityTest`. Run
  `mvn -pl evita_test/evita_long_running_tests test -P longRunning -Dtest=EvitaBackwardCompatibilityTest`.
- [ ] **API compatibility:** the `gql-breaking-changes` and `openapi-breaking-changes` skills compare the local schemas
  with the demo server. Every break they find must belong to an issue labelled `breaking change`.
- [ ] **Breaking changes:** `./tools/list-issues.sh <milestone> <previous version>` warns about every
  `breaking change` without an upgrade note. Each one gets a `> [!IMPORTANT]` upgrade note **in the issue body** (the
  tooling does not read comments), or loses the label. Judge by whether something that worked stops working; a
  wrong result turned into a clear error, or a rare edge case, does not need the label.
- [ ] **Tests:** CI Dev is green on the release commit. The weekly `Documentation tests` and
  `All tests including long-running` runs are green or their failures are understood. Both can be started with
  `workflow_dispatch`, but they run the tests only when `dev` got commits in the last 7 days.
- [ ] **Docker image:** a manual smoke test of the canary image (`evitadb/evitadb:canary`), including
  `java -version` inside it (the base image floats on the latest JDK of its line; known JDK vulnerabilities need a
  fixed build).
- [ ] **evitadb.io:** update the canary version.
- [ ] **Internal e-commerce suite:** upgrade the evitaDB client and server, run the suite's tests, run the application
  with a full reindex and check that the front end works.

## 2. Release

- [ ] The main checkout is on `dev`, clean (`git status --porcelain` prints nothing) and pushed.
- [ ] Run `/release-pr` (type it yourself; the skill cannot be started by the model). It checks the PGP keys, reports
  dependency updates, offers the BWC test and the Kryo audit, and opens the PR `dev` → `master` titled
  `Release YYYY.N` with release notes from the milestone and the commits.
- [ ] Merge the PR. From here CI works on its own:
  - **CI Master** checks compilation, PGP keys and duplicate classes, then the release bot (a GitHub App) creates or
    fast-forwards `release_YYYY-N`.
  - **CI Release** computes the version from the existing tags, deploys to Maven Central, creates a draft GitHub
    release whose notes Claude enriches (`release-notes` skill), and dispatches **DockerHub-deploy**.
- [ ] **Check that CI Release started.** In 2026.3 the push that created `release_2026-3` started no CI Release run
  (#2296; the cause is inferred, most likely the `paths` filter of `ci-release.yml`). If no CI Release run follows
  CI Master, check that no other run, tag or draft exists for the version, then start it once with
  `gh workflow run ci-release.yml --ref release_YYYY-N -f sha=<commit the branch must point at>`. Never re-run the
  dispatch job of CI Master instead; the ADR `2026-12-14-dispatch-ci-release-for-a-new-release-branch` lists the checks.
  A branch cut before that change (#2299) has no `sha` input; leave `-f sha` out there.
- [ ] Watch the CI Release and DockerHub-deploy runs. The artifact download in DockerHub-deploy is a known weak spot.
- [ ] Review the draft release notes once the enrichment step has finished. When the release needs upgrade advice
  for everyone (for example a recommended full reindex), put it in a `> [!IMPORTANT]` block at the very top, above
  `## What's Changed`. A re-run of CI Release rewrites the draft body, so add the block right before publishing.
  - If the enrichment step ends with `Reached max turns`, the draft keeps the bare skeleton. The text written so far
    is in the run's `release-notes-vYYYY.N.0` artifact.
  - Check every breaking-change line against the upgrade note of its issue. The generated text tends to describe
    the fixed bug from the issue title and leave out the required action or the newly refused request.
  - When you edit the draft through the API, every `PATCH` must repeat `tag_name` and `name`. Without them GitHub
    detaches the draft from its tag (`untagged-…`).
- [ ] Publish the draft with `target_commitish` set to the SHA of the release commit, so the tag lands on that
  commit even if the branch moves. Publishing creates the tag and posts the notes to Mattermost
  (`notify-release.yml`).
- [ ] Announce the release on Discord, Twitter and LinkedIn.

## 3. After the release

- [ ] Check on Maven Central that every published module is there in the new version, `evita_bom` included. The
  pipeline only verifies that the upload started.
- [ ] Bump `dev` to the snapshot of the next milestone (`chore: bump project version to <milestone>-SNAPSHOT`).
  After the last release of a year this is the first version of the next year (2026.3 was followed by
  2027.1-SNAPSHOT). `/release-pr` looks the milestone up by the version in `pom.xml`, so the two must match.
- [ ] `SECURITY.md`: list the new line as supported and decide whether the oldest supported line drops out.
- [ ] Documentation: set the released version in the dependency snippets and the sample server banner
  (`use/connectors/java.md`, `get-started/run-evitadb.md`, `get-started/query-our-dataset.md`,
  `use/api/write-tests.md` under `documentation/user/en/` and their Czech mirrors under `documentation/user/cs/`).
- [ ] Demo dataset: create the new ZIP for download (the examples use the `:latest` Docker image).
- [ ] Backward compatibility: upload `evita-demo-dataset_YYYY.N.zip` to `https://evitadb.io/download/test/` and add
  the version to `EvitaBackwardCompatibilityTest`.
- [ ] Install the new version on the internal e-commerce test server.
- [ ] Close the milestone.
