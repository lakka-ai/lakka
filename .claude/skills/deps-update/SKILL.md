---
name: deps-update
description: Update every dependency in the lakka repo - npm packages, Docker images, the Caddy Go build, the Go toolchain and SHA-pinned GitHub Actions - then fix what breaks, scan for CVEs, verify with the full local CI and prepare a branch and PR, asking before every commit, push or PR. Use this whenever the user asks to update, bump, upgrade or refresh dependencies, packages, images or Actions in lakka, to do "the deps update", to clear a CVE that needs a version bump, or to check what is outdated, even if they name only one area (for example "bump the Docker images" or "is anything out of date?").
---

# Dependency update

The whole flow takes one to two hours, most of it waiting on `pnpm ci:local`. The output is a
branch `chore/deps-YYYY-MM` with grouped, signed-off commits and a PR, ready for review. A
release is a separate job (`docs/releasing.md`); stop at the PR.

## Ground rules

- **Never commit, push or open a PR without the user's OK.** Show the commit plan (groups and
  messages) and wait. Ask again before pushing and before `gh pr create`. An OK for one step is not
  an OK for the next.
- Follow CLAUDE.md: Conventional Commits, `git commit -s`, requirement IDs in commit bodies and the
  PR, ask before adding any new runtime dependency, licenses must be AGPL-compatible, never skip or
  weaken a failing test to get green.
- Use the repo's Node without changing the user's default: `fnm exec --using=$(cat .nvmrc) pnpm ...`
  (`fnm install <version>` first if missing). `engineStrict` makes pnpm refuse the wrong Node.
- Check current docs or changelogs for TanStack, Better Auth, HeroUI, Oxc, the AI SDK and Drizzle
  before fixing breakage in them. Do not rely on memory.

## 1. Preflight

- Clean tree, on an up-to-date `main`: `git status`, `git fetch origin`, `git log -1 origin/main`.
- Main's last CI must be green. If it is old, note the date: GitHub's runner images change under
  you (see "Failures that are not ours").
- Pick a branch name that is not taken: `git branch -a | grep deps`. Use `chore/deps-YYYY-MM`.
- Note baselines on `main` before changing anything, so later results have something to compare
  against: `pnpm classifier:eval` once (needs `pnpm models:fetch`), and the Trivy report below.

## 2. Survey

Build one table of everything outdated: current, latest, major or not, and where it is pinned.

**npm.** `pnpm outdated -r`. Versions are exact (`savePrefix: ''`). Also check `packageManager`
in the root `package.json` against the latest pnpm.

**Every pinned image and tool.** Do not work from memory or from the list below alone; search:

```
git grep -nE "image: |_IMAGE|@sha256:|FROM |ARG [A-Z_]*IMAGE" -- docker scripts test .github package.json
```

Known pins, as a checklist (the search above is the source of truth):

| What                           | Where                                                                                                                                                       |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Node                           | `.nvmrc`, `docker/Dockerfile` (`ARG NODE_IMAGE`), `docker/compose.e2e.yaml`, `docker/compose.demo.yaml`, `ARCHITECTURE.md`                                  |
| Postgres (pgvector)            | `docker/compose.yaml`, `docker/compose.dev.yaml`, `test/integration/context.ts`, the `ci.yml` integration matrix, `scripts/ci-local.sh` (`run_integration`) |
| Valkey                         | `docker/compose.yaml`, `docker/compose.dev.yaml`, `test/integration/context.ts`, `ARCHITECTURE.md`                                                          |
| Go and Debian for Caddy        | `docker/caddy.Dockerfile` (`GO_IMAGE`, `DEBIAN_IMAGE`)                                                                                                      |
| Caddy and its modules          | `docker/caddy/go.mod`, `go.sum`                                                                                                                             |
| Keycloak, Dex                  | `docker/compose.e2e.yaml`, `test/integration/keycloak.ts`, `test/integration/dex.ts`                                                                        |
| Open WebUI, LibreChat, MongoDB | `docker/compose.compat.yaml`                                                                                                                                |
| Trivy                          | `scripts/scan.sh`                                                                                                                                           |
| actionlint                     | `package.json` (`lint:workflows`)                                                                                                                           |
| GitHub Actions                 | `.github/workflows/*.yml`, pinned by SHA with a `# vX.Y.Z` comment                                                                                          |

Then search the docs for the old version strings, since prose names versions too:
`git grep -n "<old version>"` for each one you bump.

How to find what is current:

- Image tags: check that the tag is actually published before using it. A GitHub release does not
  mean an image exists (LibreChat v0.8.8 had a release but no image).
  `docker buildx imagetools inspect <image>:<tag>`. Where the repo pins by digest, use the
  **index** digest from that output (the multi-arch list), never one architecture's digest.
- Go modules in the Caddy build, from a Go container of the version `caddy.Dockerfile` uses:
  `docker run --rm -v "$PWD/docker/caddy:/src" -w /src golang:<ver>-trixie go list -m -u all`.
- Actions: `gh api repos/<owner>/<repo>/releases/latest --jq .tag_name`, then the commit for that
  tag with `gh api repos/<owner>/<repo>/commits/<tag> --jq .sha`. Keep the `# vX.Y.Z` comment.

## 3. Ask the user

Before changing anything, show the survey and ask:

- **Majors**, one by one, with what each breaks (read its changelog first). Hold `@types/node` at
  the major of the Node runtime.
- **Known holds** from the last run (see the last deps PR's description, `gh pr list --search
  "chore/deps" --state merged`). Ask whether to retry each.
- **Anything unusual you found**: a pin the last update missed, a package past end of life, a
  license change.

## 4. Update, in groups

One group per commit, so a failure can be traced to one commit and reverted alone. The usual
groups, roughly in this order:

1. Node and Valkey (and Postgres if it moved), in images and docs
2. Caddy, its modules, and the Go toolchain image
3. Test-only images (Keycloak, Dex, Open WebUI, LibreChat, MongoDB)
4. CI pins: Actions, Trivy, actionlint
5. pnpm itself (`packageManager`, `pnpm/action-setup`)
6. Auth and server: better-auth, fastify, pg-boss
7. The AI SDK and providers
8. The MCP SDK
9. OpenTelemetry
10. Web and site packages
11. Test and lint tooling: vitest, Playwright, oxlint, oxfmt, openai (compat tests)
12. onnxruntime-node (classifier runtime)
13. Security-only fixes the scan finds (one commit per CVE group)

Commands:

- `pnpm up -r <pkg>@<version>` for direct dependencies.
- For a transitive package with a CVE, refresh within its ranges:
  `pnpm up -r --depth Infinity <pkg>`. Prefer that to an `overrides` entry: a temporary override
  reverts as soon as it is removed, and a permanent one is policy someone has to maintain. If the
  refresh lands on a newer minor than the minimal fix, say so to the user and let them choose.
- Go: `go get <module>@<version> && go mod tidy` in the Go container above.
- An oxfmt bump can reformat files: run `pnpm format` and commit that with the oxfmt bump.

Things in `pnpm-workspace.yaml` that a bump interacts with:

- `patchedDependencies` targets an exact version. Bumping the package means the patch no longer
  applies: check whether the new version contains the fix (then delete the patch), or regenerate
  the patch, or hold the package. Tell the user which.
- `allowBuilds`: a new package with an install script needs an explicit decision there.
- `overrides`: leave the better-auth peer overrides alone; their comment says why.

## 5. Scan

`pnpm scan` is CI's gate: it fails only on HIGH and CRITICAL findings with a fix. MEDIUM and LOW
findings with a fix pass silently, so run a full report too and fix what is fixable inside the
existing ranges (fast-uri slipped through this way once):

```
docker run --rm -v lakka-trivy-cache:/root/.cache -v "$PWD:/src:ro" <trivy image from scripts/scan.sh> \
  fs --scanners vuln --ignore-unfixed --skip-dirs /src/.claude --ignorefile /src/.trivyignore /src
```

`--skip-dirs /src/.claude` keeps leftover worktrees from other sessions out of the report.
Scan the images too once `ci:local image` has built them (`pnpm scan <image>...`). For each finding,
note whether it ships in an image or is dev-only; that goes in the PR.

## 6. Verify

After each group, the fast checks: `pnpm typecheck && pnpm lint && pnpm test`. Add
`pnpm test:integration` after anything touching `core`, `db`, auth or budgets.

Classifier: after any onnxruntime or tokenizer change, run `pnpm classifier:eval` at least three
times and report mean and variance against the baseline from preflight (CLAUDE.md requires it).

Then the full local CI. `pnpm ci:local` clones **HEAD**, so it tests commits, not the working tree:
get the user's OK on the local commits first (no push yet), then run every job:

```
fnm exec --using=$(cat .nvmrc) pnpm ci:local
```

Jobs: check, dco, site, integration-pg16, integration-pg18, image, out-of-process, upgrade, stack.
It takes 45 to 60 minutes; run it in the background. Logs are kept in the temp directory it
prints. To rerun one job: `pnpm ci:local stack`.

### When something fails

1. Read the failure, then find which package caused it. Bisect on a scratch branch: revert one
   candidate group (or one package) and rerun only the failing job. Delete the scratch branch after.
2. Search the package's issue tracker for the symptom before debugging our code. Two past cases:
   - Playwright 1.65 (Firefox 159) crashed in `test/site/every-state.spec.ts` when axe ran after a
     `getByRole` lookup: upstream microsoft/playwright#43967. Held at 1.64.1.
   - HeroUI 3.2.7 made `settled()` in `test/axe.ts` time out in `test/e2e/spend.spec.ts`. Cause
     not found; held at 3.2.6.
3. If the fix is ours and small, fix it in the group's commit. If it is upstream, or ours and
   large, **hold** the package at the last good version, in its own commit
   (`build(deps): hold <pkg> at <version>`) whose body says why and links the issue. Offer the
   investigation to the user as a follow-up rather than doing it inside the deps branch.

### Failures that are not ours

If a job fails on GitHub but passes locally, compare the runner image version in the job log
("Runner Image" group) with main's last green run before blaming a dependency. Once, MongoDB 8.0
refused to start on a new Ubuntu runner kernel; the fix was MongoDB 9.0.4. If a failing
container's output is missing from the "Logs on failure" step in `ci.yml`, add it there first.

## 7. Commits

Propose the full commit list and wait for the OK. Format:

```
build(deps): MCP SDK 2.4.0

<what changed and why, and anything that needed a code change>

TL-1
```

Use `fix(deps):` when the commit fixes a CVE and name the CVEs in the subject. Requirement IDs
must be real: look each one up in `docs/requirements.md` instead of guessing. The usual ones:

| Group                         | IDs                                               |
| ----------------------------- | ------------------------------------------------- |
| Test images, compat apps      | API-6, NF-C1 (Keycloak and Dex: ID-2)             |
| Auth (better-auth)            | ID-2                                              |
| Any CVE fix, scanning         | NF-S7                                             |
| AI SDK and providers          | PR-4 (BG-5 if usage or cost reporting is touched) |
| MCP SDK                       | TL-1                                              |
| OpenTelemetry                 | OB-1                                              |
| Web packages, browsers        | NF-A1, NF-C3                                      |
| onnxruntime, classifier model | RT-4, NF-D5                                       |

`pnpm check:dco` before asking to push.

## 8. Push and PR

Ask before pushing, and again before opening the PR. The PR description covers:

- **Updated**: by group, with versions.
- **Security fixes**: each CVE, its rating, the package, old and new version, and whether it ships
  in an image.
- **Held back**: each package, the version it stays at, why, and the upstream issue.
- **Decisions to review**: anything the reviewer might choose differently (a newer minor than the
  minimal CVE fix, a dropped patch).
- **Verification**: every `ci:local` job with its result, the scan results, classifier eval
  numbers if run, and anything not verified (the other architecture, for one).
- The requirement IDs.

After opening it, check GitHub CI on both architectures. Then tell the user what is left: review,
merge, and whether a release should follow (`docs/releasing.md`).
