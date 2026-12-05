# Workflow — EARS Specs

## Makefiles

- [ ] **STACK-WF-001**: Each buildable directory (every Go module, the Angular app in `apps/web`, the CDK app in `infra`) shall have a `Makefile` with `build`, `test`, `lint` and `all` targets.
- [ ] **STACK-WF-002**: Where a buildable directory is deployed, its `Makefile` shall provide a `deploy` target.
- [ ] **STACK-WF-003**: The root `Makefile` shall provide `build-web`, `test-web`, `test-api`, `test-jobs` and `test-infra` targets that delegate to the corresponding modules' `Makefile` targets.
- [ ] **STACK-WF-004**: CI and deploy workflows shall run build, test, lint, synth and deploy steps only through `make` targets invoked in the relevant module directory.
- [ ] **STACK-WF-005**: When the root `test-infra` target runs, it shall build every Lambda module whose `dist/bootstrap` is missing before running the infra tests.
- [ ] **STACK-WF-006**: When the root `test-web` target runs, it shall run the web build, locate Puppeteer's Chrome (installing it if absent), and run the web tests with that Chrome as `CHROME_BIN`.

## Toolchain

- [ ] **STACK-WF-010**: The repository root shall contain an `.nvmrc` declaring Node `24`.
- [ ] **STACK-WF-011**: Each npm project (`apps/web`, `infra`) shall set `engine-strict=true` in its `.npmrc`.
- [ ] **STACK-WF-012**: Each npm project (`apps/web`, `infra`) shall declare Node 24 in the `engines` field of its `package.json`.
- [ ] **STACK-WF-013**: Makefiles, CI workflows and hooks shall install npm dependencies with `npm ci`, never `npm install`.
- [ ] **STACK-WF-014**: Each CI or deploy job that runs npm shall set up Node 24 with npm caching keyed on that project's `package-lock.json`.
- [ ] **STACK-WF-015**: Each CI or deploy job that runs Go shall set up the Go version declared in the module's `go.mod`.

## Go Modules

- [ ] **STACK-WF-020**: Each Go module's `lint` target shall run `go vet`, `staticcheck` and `revive` with the shared `apps/revive.toml`.
- [ ] **STACK-WF-021**: Each Go module's `deps` target shall install `staticcheck` and `revive`.
- [ ] **STACK-WF-022**: Each Go module's `test` target shall run `go test -race` over all packages.
- [ ] **STACK-WF-023**: Each Go module shall provide a `coverage-check` target that fails when total statement coverage is below 80%.
- [ ] **STACK-WF-024**: Each Lambda Go module's `build` target shall produce a static (`CGO_ENABLED=0`) `linux/arm64` binary built with the `lambda.norpc` tag at `dist/bootstrap` inside the module directory.
- [ ] **STACK-WF-025**: The API Lambda module's `build` target shall stamp the short git commit hash into `main.version`.

## Formatting

- [ ] **STACK-WF-030**: The repository root shall contain a `.prettierrc.json` setting print width 120, single quotes, semicolons, 2-space indentation, no trailing commas and LF line endings.
- [ ] **STACK-WF-031**: The root `make prettier` target shall format `apps/web`, `infra` and the rest of the repository in place.
- [ ] **STACK-WF-032**: The root `make prettier-check` target shall fail when any file in `apps/web`, `infra` or the rest of the repository is not Prettier-formatted, without modifying files.
- [ ] **STACK-WF-033**: The `apps/web` `lint` target shall run the Prettier check.

## CI and Deploy

- [ ] **STACK-WF-040**: The repository shall have one CI workflow per area (`ci-api`, `ci-jobs`, `ci-web`, `ci-infra`), each triggerable by `workflow_dispatch` and `workflow_call`.
- [ ] **STACK-WF-041**: When a CI workflow starts for a ref on which the same workflow is already running, the running instance shall be cancelled.
- [ ] **STACK-WF-042**: The CI steps for each Go module shall run through a shared composite action that sets up Go, runs `make test`, then runs `make deps` and `make lint`.
- [ ] **STACK-WF-043**: The `ci-infra` workflow shall run, in order, `make build`, the shared Lambda-binary build action, `make test` and `make synth` for `infra`.
- [ ] **STACK-WF-044**: When a push to `main` changes files under `infra/`, `apps/api/`, `apps/jobs/`, or the infra CI, deploy or Lambda-build workflow files, the `deploy-infra` workflow shall run `ci-infra` and, if it passes, deploy the CDK stack.
- [ ] **STACK-WF-045**: The `deploy-infra` workflow shall obtain AWS credentials by assuming an IAM role through GitHub OIDC, never from stored access keys.
- [ ] **STACK-WF-046**: When a push to `main` changes files under `apps/web/` or the web deploy workflow, the `deploy-web` workflow shall run the web `lint`, `test` and `deploy` targets.
- [ ] **STACK-WF-047**: While a `deploy-web` run is in progress, a newly triggered `deploy-web` run shall wait for it rather than cancel it.
- [ ] **STACK-WF-048**: The `deploy-infra` and `deploy-web` jobs that deploy shall run in the GitHub `prod` environment and read their secrets from it.
- [ ] **STACK-WF-049**: If the web build in `deploy-web` changes `apps/web/netlify.toml`, then the workflow shall commit that file to `main` with a message containing `[skip ci]`.

## Claude Code Hooks

- [D] **STACK-WF-050**: While the repository contains at least one buildable module, `.claude/settings.json` shall register `.claude/hooks/session-start.sh` as a SessionStart hook.
- [D] **STACK-WF-051**: When the SessionStart hook runs outside a cloud session (`CLAUDE_CODE_REMOTE` is not `true`), it shall exit without changes.
- [D] **STACK-WF-052**: When the SessionStart hook runs in a cloud session, it shall install Node 24 and put it ahead of any other Node on `PATH` for the hook and for the session's later shell commands.
- [D] **STACK-WF-053**: When the SessionStart hook runs in a cloud session, it shall run `npm ci` in each npm project (`apps/web`, `infra`) using Node 24.
- [D] **STACK-WF-054**: When the SessionStart hook runs in a cloud session, it shall install `staticcheck` and `revive` and put `$(go env GOPATH)/bin` on `PATH` for the session's later shell commands.
- [D] **STACK-WF-055**: While the repository contains at least one buildable module, `.claude/settings.json` shall register `.claude/hooks/stop-hook.sh` as a Stop hook.
- [D] **STACK-WF-056**: When the Stop hook runs and `git status --porcelain` is empty, it shall exit without running any check.
- [D] **STACK-WF-057**: When the Stop hook runs and the working tree has changes, it shall run `make prettier`.
- [D] **STACK-WF-058**: When the Stop hook runs and files under `apps/web/` have changed, it shall run `make build-web` and then `make test-web`.
- [D] **STACK-WF-059**: When the Stop hook runs and files under `apps/api/` have changed, it shall run `make test-api`.
- [D] **STACK-WF-060**: When the Stop hook runs and files under `apps/jobs/` have changed, it shall run `make test-jobs`.
- [D] **STACK-WF-061**: When the Stop hook runs and files under `infra/` have changed, it shall run `make test-infra`.

## Agents

- [x] **STACK-WF-070**: The root `make sync-plugins` target shall copy the agents and skills of each plugin in the `Makefile`'s `PLUGINS` list from `jbaranski/jeff-claude` into `.claude/agents/` and `.claude/skills/`.
- [x] **STACK-WF-071**: The root `Makefile`'s `PLUGINS` list shall contain `jeff-plugin-angular`, `jeff-plugin-aws-solution-architect`, `jeff-plugin-golang`, `jeff-plugin-project`, `jeff-plugin-tailwind`, `jeff-plugin-typescript` and `jeff-plugin-shell-bash`.
- [ ] **STACK-WF-072**: When code is written for a change, it shall be written by the jeff developer agent for the code's stack (Angular, Go, AWS infrastructure, TypeScript, Tailwind, or shell).
- [ ] **STACK-WF-073**: When a jeff developer agent finishes a change, the matching jeff reviewer agent shall review it.
- [ ] **STACK-WF-074**: When a jeff reviewer agent reports findings, the developer agent for that stack shall implement them.
- [ ] **STACK-WF-075**: If a session ends while a plan awaits the user's approval, then the next session shall present the plan again and wait for explicit approval before writing code, regardless of session resumption or context compaction.

## Dependencies and Scripts

- [ ] **STACK-WF-080**: `.github/dependabot.yml` shall contain one `gomod` entry for each directory containing a `go.mod`.
- [ ] **STACK-WF-081**: `.github/dependabot.yml` shall contain one `npm` entry for each directory containing a `package.json`.
- [ ] **STACK-WF-082**: Each Dependabot entry shall check weekly and group all of its directory's updates into one pull request.
- [ ] **STACK-WF-083**: One-off operational programs (manual data fixes and migrations) shall live under `backbook/`, with no test files, and shall not be built or run by CI.
