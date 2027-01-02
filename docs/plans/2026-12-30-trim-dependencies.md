# Plan: Trim and upgrade dependencies, embed the release config

Date: 2026-12-30
Status: IMPLEMENTED in #236, released as 2.0.10 on 2026-12-31

## Goal

Remove every dependency this package does not need, move the `@ivuorinen/semantic-release-config` rules into this repo, and upgrade what stays.

**This also fixes a broken release.** Since #232 (shared config 4.0.0), the next release on `main` would fail while writing its notes.
The publish action runs semantic-release 25.0.9, and the preset that 4.0.0 brings needs version 26.
I reproduced the error locally. No release has been due since #232, so CI has not shown it.

## Scope & constraints

- **Remove:** `@ivuorinen/semantic-release-config`, the only dev dependency. It accounts for most of the 466 lockfile entries; 79 remain.
- **Keep `markdownlint-cli`:** `base-configs` and `semver-ranger` run its `markdownlint` command without declaring it. Removing it would break both.
- **Keep `@ivuorinen/config-checker`:** `scripts/postinstall.cjs` loads it to write the starter config. It has no dependencies of its own.
- **Must not change:** `index.json`, the exports, the supported Node versions, the postinstall behavior, or which commits trigger a release.

## Tasks

Tasks 2 to 4 only work together, so everything goes in one PR.

1. Create the branch `chore/trim-dependencies` from `main` and commit this plan to it.
    - Files: `docs/plans/2026-12-30-trim-dependencies.md`
    - Verify: the commit contains only that file.
2. Replace `extends` with the full rules: release rules, note sections, and the npm and GitHub plugins.
    - Files: `.releaserc.json`
    - Use the same content as `config-checker` (#290). Hidden types carry both `hidden` and `effect`, so preset 9 and preset 10 both hide them.
    - Verify: 20 sample commit messages give the same release types and notes as shared config 4.0.0 on semantic-release 26.
3. Make the publish job independent of `node_modules`.
    - Files: `.github/workflows/publish.yml`, `.github/zizmor.yml`
    - Add `extra_plugins: conventional-changelog-conventionalcommits@9.3.1`, with a comment saying why and when to remove it.
    - Delete the corepack, cache and install steps, which nothing in that job uses any more.
    - Drop `publish.yml` from the zizmor `adhoc-packages` ignore list. This makes the lint stricter.
    - Verify: actionlint and zizmor pass, and `publish.yml` no longer mentions corepack or yarn.
4. Remove the dev dependency and upgrade the rest.
    - Files: `package.json`, `yarn.lock`
    - `markdownlint-cli` to `^0.50.1`, `@ivuorinen/config-checker` to `^2.7.1`, then `yarn up -R '*'` for indirect packages. Yarn 4.19.0 is already the latest.
    - Verify: `yarn install --immutable` and all 12 tests pass, and osv-scanner reports only the `katex` advisory already ignored here.
5. Upgrade the pinned corepack from 0.35.0 to 0.37.0.
    - Files: `.github/workflows/test.yml`, `.github/workflows/pr-lint.yml`
    - Verify: the Node 26 test job passes in CI.
6. Correct the comment that says the shared config decides releases; it is now `.releaserc.json`.
    - Files: `.github/dependabot.yml`
    - Verify: `rg --hidden semantic-release-config` finds only the comment in `publish.yml` and this plan.
7. Run the full check and prepare the PR as `fix(deps): …`, which releases 2.0.10.
    - Verify: `pre-commit run --all-files` and `yarn test` pass. After the merge, 2.0.10 is on GitHub and npm with the expected notes.

## Adversarial hardening

- **complexity:** Checked each dependency for a real user. Cut three publish steps.
  Also cut a test comparing the rules with the shared package, which would bring the dependency back.
- **review:** Checked the 4.0.0 source. It loads its preset by file path, so a straight copy would break; task 2 names the preset instead.
- **security:** Checked the publish job, which holds the release credentials.
  It stops installing the 466-entry tree and adds 5 packages, none with install scripts.
- **errors / leaks:** Checked where a release can fail.
  Notes are written before the tag and the npm publish, so a failure there ships nothing. No task opens a resource.
- **migrations:** Not applicable, as there is no schema or stored data.
- **concurrency:** Checked the publish concurrency group, which stays as is. Dependabot PR #235 edits a package this removes, so it becomes obsolete.
- **contract:** Installed the packed result in an empty npm project. The starter file and the `markdownlint` command both work. A patch release fits.
- **arch:** Checked `docs/audit/arch-profile.md`. Its only listed package import, postinstall to `config-checker`, stays.
- **perf:** Checked the CI install, which gets smaller. No runtime code changes.
- **tests:** Ran tasks 2 and 4 in a scratch copy, and their checks passed. Only a real release proves publishing, so task 7 checks 2.0.10 after the merge.
- **config:** Checked `.yarnrc.yml` and `osv-scanner.toml`. Both still apply: `config-checker` uses the age-gate exemption, and `katex` is still installed.
- **observability:** Checked the publish log. It still shows the semantic-release version, loaded plugins and release decision.
- **privacy, a11y, i18n:** Not applicable. The change handles no personal data, UI or translated text.

## Rollback / abort

- Before the merge: close the PR.
- If the release fails after the merge: fix forward. Reverting brings back the setup that cannot write notes.
- If 2.0.10 is faulty: fix it in 2.0.11. Consumers can pin 2.0.9 meanwhile.

## Open questions & accepted risks

- **Decided 2026-12-31:** `config-checker` stays.
- **Decided 2026-12-31:** this plan is committed to git. That is not approval to implement it.
- **Accepted:** later changes to the shared release rules will not reach this repo. That is the cost of embedding them.
- **Accepted:** Renovate does not track the preset in `extra_plugins`.
  Remove it when the publish action moves to semantic-release 26, which includes the preset.
- **Assumed:** "packages" means npm packages.
  Left to Renovate: `ivuorinen/actions` (v2026.12.29 is out), the shfmt hook (v3.15.0-1) and the zizmor hook (v1.34.0).
