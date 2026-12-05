---
parent: high-level-design
prefix: STACK
---

# Stack

## Context and Design Philosophy

The stack is the set of project and infrastructure patterns an application is built on: repository layout, build and CI conventions, the shape of the API and its infrastructure, and the conventions of the web frontend. It is deliberately independent of any product. Nothing in this subtree names a product, its domain, or its data; the same folder can be copied into another project unchanged.

Product designs depend on the stack and cite its spec IDs; the stack never depends on a product design. Values that differ per project — the stack and project names, table names and key schemas, domains, the deployment region, which screens exist — are decided in the product's own designs. Where a stack spec needs such a value, it refers to "the project's" value rather than naming one.

Five principles shape every part of the stack:

- **The API is driven by a spec, not by convention.** An OpenAPI document is the source of truth for the HTTP API; code and infrastructure follow it, and a person confirms every change to it.
- **`make` is the only entry point.** Every buildable directory has a `Makefile` with the same standard targets, and CI calls `make`, so local and CI behavior cannot drift apart.
- **Small, single-purpose Lambdas.** One Lambda serves synchronous HTTP; all other work is its own module triggered by an event source.
- **One environment, hardcoded names.** Each project runs in one AWS account and region. Resource names such as DynamoDB table names are constants in code, not configuration.
- **Every phase of work is reviewed.** Code is written by a stack-specific developer agent and reviewed by the matching reviewer agent before it is done.

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    SPA["Angular app<br/>(Netlify)"]
  end
  Cognito["Cognito user pool<br/>+ hosted UI"]
  APIGW["API Gateway REST API<br/>(Cognito authorizer)"]
  API["apps/api<br/>Go Lambda"]
  Jobs["apps/jobs/*<br/>Go Lambdas"]
  DDB[("DynamoDB")]
  Events["SQS / EventBridge /<br/>DynamoDB Streams / Cognito triggers"]

  SPA -- "OAuth code + PKCE" --> Cognito
  SPA -- "HTTPS + ID token" --> APIGW
  APIGW --> API
  API --> DDB
  Events --> Jobs
  Jobs --> DDB
```

## Repository Layout

```
apps/
  web/        Angular app, deployed to Netlify
  api/        Go Lambda serving the REST API; openapi.yaml is its source of truth
  jobs/       One Go module per event-triggered Lambda
infra/        AWS CDK app (TypeScript): the only place AWS resources are declared
backbook/     One-off Go programs for manual data fixes and migrations
.github/      CI and deploy workflows, composite actions, Dependabot
.claude/      Claude Code agents, skills, hooks and settings
```

## Components

| Component | Folder | Prefix | Covers |
|---|---|---|---|
| Workflow | `workflow/` | `STACK-WF` | Makefiles, toolchain versions, formatting, CI and deploy workflows, Claude Code hooks and agents, Dependabot, one-off scripts |
| API | `api/` | `STACK-API` | The OpenAPI-first contract, Go service layout, endpoint and parameter registration, DynamoDB naming conventions |
| Infra | `infra/` | `STACK-INFRA` | The CDK app, resource defaults, API Gateway, Cognito, infra tests |
| Web | `web/` | `STACK-WEB` | The Angular app's structure, sign-in wiring, loading indicator, display formatting, Netlify and content security policy, web tests |

## Adopting the Stack in a Project

The stack is adopted by copying this folder; it assumes the project uses linked-intent development with an HLD at `docs/high-level-design.md`.

1. Copy `docs/intent/stack/` into the project's `docs/intent/`, unchanged.
2. In the project's HLD, add the stack to the design components and state that product designs cite `STACK-*` specs rather than restating them.
3. In the project's instruction file (`AGENTS.md` or `CLAUDE.md`), add `docs/intent/stack/` to the navigation table.
4. Record the project-specific values — project and stack names, table names and key schemas, domains, region, Cognito sign-up and identity-provider choices, visual style — in the project's own designs.
5. Set every spec marked `[x]` in the copied spec files to `[ ]`, then mark `[x]` only what already exists and is tested in the new project. Leave `[D]` specs deferred.

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| Where stack conventions live | A product-independent design subtree with its own EARS specs | Agent instruction files (CLAUDE.md); conventions spread through each product design | Specs cascade and are tested like any other intent, and a self-contained folder can be reused across projects. Instruction files are not part of the arrow; spreading conventions through product designs repeats them and ties them to one product. |
| Synchronous compute | One API Lambda; background work in separate event-triggered Lambdas | One Lambda per endpoint; one service doing everything | One API Lambda keeps routing and shared code in one module with one cold-start profile. Separating background work keeps the API's latency and permissions independent of jobs. |
| Resource names | Hardcoded constants | Environment variables per resource | Each project runs as one environment that never changes; configuration indirection adds code and failure modes with no benefit. |
| Build entry point | `make` targets in every module, called by CI | Raw `go`/`npm` commands in workflow YAML | A single entry point keeps local and CI behavior identical. |

## Open Questions & Future Decisions

### Deferred

1. A second environment (staging) is out of scope; adding one would revisit hardcoded resource names.

## References

- Child designs: `workflow/workflow-design.md`, `api/api-design.md`, `infra/infra-design.md`, `web/web-design.md`
- Agents and skills: synced from `jbaranski/jeff-claude` (see `STACK-WF`)
