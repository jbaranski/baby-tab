---
parent: stack
prefix: STACK-WF
---

# Workflow

## Context and Design Philosophy

Workflow covers how code in a stack project is built, checked, formatted, delivered and written: Makefiles, toolchain pinning, CI and deploy workflows, Claude Code hooks and agents, dependency updates, and one-off operational scripts. Its goal is that the same commands run the same way on a laptop, in a cloud agent session, and in CI.

## Makefiles

Every buildable directory — each Go module, the Angular app, the CDK app — has a `Makefile` with the standard targets `build`, `test`, `lint` and `all`, plus `deploy` where the module is deployed. The root `Makefile` provides repository-wide targets that delegate to them (`build-web`, `test-web`, `test-api`, `test-jobs`, `test-infra`, `prettier`, `prettier-check`, `sync-plugins`), so any check can be run from the root. CI calls these targets; workflow YAML never contains raw build, test, lint or deploy commands. Dependency installation (`npm ci`, tool setup actions) is the only exception.

Infra tests synthesize Lambda assets from each module's `dist/bootstrap`, so the root `test-infra` target builds any missing Lambda binary first. Web tests need headless Chrome, so the root `test-web` target finds Puppeteer's Chrome and installs it when missing.

## Toolchain

Node is pinned to 24 at three levels: `.nvmrc` at the root for nvm users, `engine-strict=true` with a matching `engines` field in each npm project so the wrong Node fails immediately instead of rewriting a lock file, and the session-start hook for cloud agent sessions. Dependencies are always installed with `npm ci`, which never modifies `package-lock.json`.

Go modules take their Go version from `go.mod`. Each Go module lints with `go vet`, `staticcheck` and `revive` (configured by a shared `revive.toml` under `apps/`), tests with the race detector, enforces 80% coverage through a `coverage-check` target, and builds Lambdas as static ARM64 Linux binaries at `dist/bootstrap` — never elsewhere, because infra tests read them from there.

## Formatting

Prettier formats the whole repository from a root `.prettierrc.json`. `make prettier` writes and `make prettier-check` verifies; the web app's `lint` target runs the check. Formatting runs before every commit, enforced by the Stop hook once the hook exists.

## CI and Deploy

There is one CI workflow per area — API, jobs, web, infra — each runnable on demand and callable from other workflows, and each cancelling a superseded run for the same ref. Go modules share a composite action (set up Go, `make test`, `make deps`, `make lint`), and Lambda builds share a second one. Deploy workflows run on pushes to `main` that touch their area: infra deploys run the infra CI first and assume an AWS role through GitHub OIDC, and web deploys lint, test and publish to Netlify without ever cancelling an in-flight deploy. Deploy workflows run in the GitHub `prod` environment, which holds their secrets. When a web build updates the content security policy hashes (see `STACK-WEB`), the deploy commits the updated `netlify.toml` back to `main`.

## Claude Code Hooks

Two repository hooks keep agent sessions consistent with CI. They exist only once the repository has buildable code, because before that they would have nothing to install or check:

- **SessionStart** — in cloud sessions only, installs Node 24 ahead of the container's Node, runs `npm ci` in each npm project, and installs the Go lint tools on `PATH`.
- **Stop** — when the working tree has changes, runs `make prettier`, then the build and test targets for each changed area.

## Agents

Agents and skills come from `jbaranski/jeff-claude`, copied into `.claude/` by `make sync-plugins` from the plugin list in the root `Makefile`. Every code change is implemented by the developer agent for its stack, reviewed by the matching reviewer agent, and the developer agent then implements the review's findings. Approval gates survive session boundaries: a plan awaiting approval when a session ends is presented again at the start of the next, and resuming or compacting a session is never taken as approval.

## Dependencies and Scripts

Dependabot does not discover modules, so `.github/dependabot.yml` lists every `go.mod` and `package.json` directory explicitly, each updated weekly with all of its updates grouped into one pull request.

One-off programs that fix or migrate data by hand live in `backbook/`. They are run locally by a person, have no tests, and are not part of CI.

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| Node version enforcement | `.nvmrc` + `engine-strict` + session-start hook | `.nvmrc` alone | `.nvmrc` only helps nvm users with auto-switching; `engine-strict` stops a wrong Node before it corrupts `package-lock.json`, and the hook covers cloud sessions whose container Node is older. |
| When hooks are added | Once the first buildable module exists | Immediately, with nothing to run | A hook that installs or checks nothing is noise and fails on missing directories. |
| Code authorship | Stack-specific developer agent, then reviewer agent, then developer applies findings | A single general agent; review only by the user | Stack-specific agents carry each stack's conventions; an independent review pass catches what the author missed before the user sees it. |
| Agent and skill source | Copied from `jbaranski/jeff-claude` by `make sync-plugins` | Hand-maintained copies per project; Claude Code plugin installs | One upstream source keeps projects consistent; copying into `.claude/` makes the agents available to cloud sessions without a marketplace install. |
| Operational scripts | `backbook/`, untested, outside CI | Tested, CI-built tools | They run once, by hand, against production data, by a person who reads them first; test infrastructure would cost more than the scripts. |
| CSP hash commit-back | Deploy workflow commits the updated `netlify.toml` | Fail the deploy when hashes are stale | A dependency bump can change a build-generated inline script; committing the new hash keeps the deployed site working without a manual step. [inferred] |

## Open Questions & Future Decisions

### Deferred

1. A pull-request CI trigger: the per-area CI workflows run on demand and from deploy workflows only.

## References

- `../stack-design.md` — principles and repository layout
- `../web/web-design.md` — content security policy hashing
