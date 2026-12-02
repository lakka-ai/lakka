---
name: release
description: Cut a lakka release - check main for fixable vulnerabilities first, tag a commit whose CI passed, watch the release workflow, verify what it published, replace the generated notes with hand-written ones in the previous release's structure, and open the docs PR that records the new version - asking before the tag push, before the notes go up and before every commit, push or PR. Use this whenever the user asks to release, cut, tag or publish a version of lakka (v1.0.0-beta.N, rc, or a stable v1.x), to write or fix release notes, or to "record the release" in the docs, even if they ask for only one of those steps.
---

# Release

`docs/releasing.md` is the process; read it first, since it may have changed. This skill adds
what the doc leaves to the person running it: the checks before tagging, the notes, and the docs
PR. One release takes about an hour, most of it waiting on CI and the release workflow.

## Ground rules

- **Pushing the tag publishes images and the bundle publicly and cannot be quietly undone.** Ask
  before it, naming the tag and the commit.
- Show the notes draft and wait for the OK before it goes on the release page.
- Ask before committing, pushing and opening the docs PR. Open it for review; do not merge it.
- Never move or force-push a tag. If the workflow fails, nothing is published
  (`docs/releasing.md`): ask before deleting the tag, fix through a normal PR, and tag again.
- Use the repo's Node without changing the user's default: `fnm exec --using=$(cat .nvmrc) pnpm ...`.

## 1. Version and contents

- Last release: `git tag -l 'v*' --sort=-v:refname | head -3`. Confirm the new version with the
  user if they did not name it. Prerelease (`-beta.N`, `-rc.N`) or stable changes the notes and
  docs (see step 7).
- Milestone release? Its gate must be recorded in `docs/gates/` (`docs/releasing.md`, step 1).
- What is in it: `git fetch origin --tags`, then `git log --oneline <prev>..origin/main`, and the
  PRs from its merge commits (`git log --merges --format=%s <prev>..origin/main`, then
  `gh pr view <n>` for each). Do not search PRs by merge date: PRs merged on the previous release's
  day before its tag are already in it. Leave out the previous release's own docs PR. Sort the rest
  into security fixes, dependency updates, user-facing changes, and contributor-only changes.
- What an operator has to know, checked rather than assumed:
  - migrations: `git diff --name-only <prev> origin/main -- packages/db/migrations`
  - configuration: `git diff <prev> origin/main -- packages/core/src/config.ts docker/compose.yaml`
  - API and headers: `git diff --stat <prev> origin/main -- apps/api/src packages/contracts`
  - bundled images: `git diff <prev> origin/main -- docker/compose.yaml | grep image`

## 2. Security check before tagging

A newer vulnerability database finds things in the previous release that main may or may not fix.
Find them now, not after the tag.

1. Scan the previous release's published images at every severity, from a scratch directory:

   ```
   docker pull ghcr.io/lakka-ai/lakka:<prev>
   docker image save ghcr.io/lakka-ai/lakka:<prev> -o <scratch>/lakka.tar
   docker run --rm -v lakka-trivy-cache:/root/.cache -v <scratch>:/work <trivy image from scripts/scan.sh> \
     image --scanners vuln --ignore-unfixed --format json -o /work/lakka.json --input /work/lakka.tar
   ```

   The same for `ghcr.io/lakka-ai/lakka-caddy`. Delete the `.tar` files afterwards.

2. Scan main's lockfile at every severity (`scripts/scan.sh` gates only HIGH and CRITICAL):

   ```
   docker run --rm -v lakka-trivy-cache:/root/.cache -v "$PWD:/src:ro" <trivy image> \
     fs --scanners vuln --ignore-unfixed --skip-dirs /src/.claude --ignorefile /src/.trivyignore /src
   ```

3. For each finding in the previous release, check whether main has the fix: compare versions in
   `pnpm-lock.yaml` and `docker/caddy/go.mod` between `<prev>` and `origin/main`. Debian package
   findings (apt, libc) are fixed by the release build itself, which takes Debian's security
   updates (ADR 0099); confirm those after the build, in step 5.
4. Trivy's database lags. For dependencies whose version changed since the previous release and
   that handle requests (fastify, better-auth, the TanStack packages), also read their repos'
   advisories: `gh api repos/<owner>/<repo>/security-advisories --jq '.[] | ...'`. For each one,
   check whether Lakka uses the affected feature (better-auth's settings are in
   `packages/core/src/auth/auth.ts`) and keep the reasoning for the notes.

If anything with a fix is still in main and ships in an image, **stop**. Tell the user, propose a
fix PR (usually `pnpm up -r --depth Infinity <pkg>`, inside existing ranges), and tag that PR's
merge commit once its CI passes. Dev-only findings do not block; say which they are.

## 3. CI on the exact commit

`docs/releasing.md` requires CI to have passed on the commit being tagged, on both architectures:

```
gh run list --commit <sha> --json workflowName,status,conclusion
```

If it is still running, wait with `gh run watch <id> --exit-status` in the background. Check that
`origin/main` has not moved before tagging.

## 4. Tag (ask first)

```
git tag -a <version> -m '<version>' <sha> && git push origin <version>
```

## 5. Watch the workflow, then verify what it published

```
gh run list --workflow release.yml --branch <version> --limit 1
gh run watch <id> --exit-status
```

Run the watch in the background. When it passes:

- `gh release view <version> --json isPrerelease,assets`: the prerelease flag matches the version,
  and the three assets are there (`.tar.gz`, `.sha256`, `.sigstore.json`).
- Scan both published images at every severity (as in step 2). Confirm every fix the notes will
  claim, the Debian ones included, and list what remains.
- Download the bundle into a scratch directory with `gh release download`, then:
  `shasum -a 256 -c <bundle>.sha256`, `VERSION` inside reads the version, and its
  `docker/compose.yaml` names every image by digest.
- If cosign is installed, run the `cosign verify-blob` command from `docs/releasing.md`. If not,
  say the signature was not checked locally.

## 6. Release notes (show the draft first)

Start from the previous release's notes, not from scratch:
`gh release view <prev> --json body --jq .body`. Keep its sections and wording, and change:

- the opening line's ordinal ("The seventh beta of Lakka")
- **What changed since `<prev>`**: rewrite from step 1 and step 2
- every version string, in Install, Images and Upgrading
- **Known limits**: carry over, and remove what this release fixed
- **Upgrading**: what changed for an operator (migrations, configuration, a new bundled image), and
  the "unchanged since" sentence only if step 1 proved it
- the full changelog link

How to write a security fix entry:

- Each CVE linked (`https://avd.aquasec.com/nvd/cve-...`, or the advisory URL when there is no CVE
  yet), with its rating, the package, the old and new versions, and which image ships it.
- Say what the package does in Lakka in plain words ("the API server's request validation uses
  it"). Whether a flaw was reachable is usually an inference; write it as one, not as a tested fact.
- Advisories that do not affect Lakka get one sentence naming the features Lakka does not use.
- Lead the bullet with **Upgrade from `<prev>`.** when it carries security fixes.

Write the draft to `release-notes-<version>.md` in the repo root (untracked), show it, and wait.
On the OK:

```
gh release edit <version> --notes-file release-notes-<version>.md
```

Compare the live body with the file (`gh release view <version> --json body --jq .body`; GitHub
may add a trailing newline), then delete the draft.

## 7. Docs PR (ask before commit, push and PR)

On a branch `docs/release-<suffix>` (for example `docs/release-beta.7`) off `origin/main`, replace
the previous version where it names the latest release:

- `README.md` (the latest release link)
- `docs/guide/install.md` (unpack and verify commands)
- `docs/roadmap.md` (the status line)
- `CLAUDE.md` (the current milestone line)
- `.github/ISSUE_TEMPLATE/bug_report.yml` (the version placeholder)

Then `git grep -n "<prev>" -- ':!pnpm-lock.yaml'` should find nothing that means "the latest".
For a stable release, the wording changes too: README calls the latest release a beta, and the
notes say prereleases are not tagged `latest`. Point those out to the user rather than guessing
new wording.

Checks: `pnpm check:copy` and `pnpm format:check`. Commit message, as the earlier ones:

```
docs: record the seventh release, v1.0.0-beta.7

<one paragraph: what the release carries, with PR numbers and requirement IDs>
```

Open the PR with what changed and what was verified about the release, including anything not
verified (the cosign signature, for one). The project site updates when the PR merges, since the
Pages workflow deploys on pushes to `main`.

## Report

End with: the release URL, the tagged commit, what was verified and what was not, the docs PR, and
anything left for the user (merging the docs PR, a held finding to fix next).
