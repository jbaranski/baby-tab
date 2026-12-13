---
parent: stack
prefix: STACK-INFRA
---

# Infra

## Context and Design Philosophy

Every AWS resource a stack project uses is declared in one AWS CDK (TypeScript) app in `infra/`, deployed as one CloudFormation stack to one account and region. The defaults below apply to every resource of a kind, so a new table or Lambda is correct by following the pattern rather than by remembering settings.

## CDK App

The app reads its deployment values — account, region, and the project's domain, certificate, hosted zone and Cognito callback URLs — from environment variables, loaded locally from `infra/.env` through `dotenv` and supplied in CI from the deploy environment's secrets. The region defaults to `us-east-1`; a missing account fails synthesis immediately. Every resource is tagged with the project and `ManagedBy: cdk`.

## Resource Defaults

| Resource | Default |
|---|---|
| All stateful resources | `RemovalPolicy.DESTROY` |
| DynamoDB tables | on-demand billing; point-in-time recovery on |
| Lambda functions | `provided.al2023` runtime, ARM64, X-Ray tracing off, built from the module's `dist/bootstrap` |
| Lambda log groups | 5-day retention |
| IAM | the exact actions on the exact resource ARNs a function needs |

IAM resource wildcards appear only where referencing a construct's ARN would create a CDK dependency cycle — for example a Cognito trigger Lambda that updates users in its own pool — and then are scoped as narrowly as the pseudo-parameters allow, with a comment explaining the cycle.

## API Gateway

The API is a REST API with stage-level throttling and with each resource and method registered explicitly (see `STACK-API`). Methods use a Cognito user pool authorizer reading the `Authorization` header unless the OpenAPI spec marks them public. One shared request validator with parameter validation is attached to methods that have required query parameters. CORS allows only the app's origin and the local development server at `http://localhost:4200`, and 4XX and 5XX gateway responses carry the same CORS headers so the browser can read errors, and the same `code`-plus-`error` body the Lambda returns, so every error the frontend sees has a code. API Gateway answers an unregistered path or method with its `MISSING_AUTHENTICATION_TOKEN` response, status 403 by default; the stack sets that response's status to 404 so the status and the `not_found` code agree.

## Cognito

One user pool signs users in by email (case-insensitive), auto-verifies email, and recovers accounts by email only. The app client is public — no secret — and uses the OAuth authorization code grant through the hosted UI with the `openid`, `email` and `profile` scopes; the frontend adds PKCE. The hosted UI is served on a custom domain. All user pool triggers are handled by a single Go Lambda, `apps/jobs/cognito-event-handler`, which branches on the trigger source; its post-confirmation branch creates the user's profile (see `STACK-API`). Anyone can sign up through the hosted UI, and Cognito's own email-and-password accounts are the only identity provider.

## Infra Tests

Infra tests synthesize the stack with the CDK assertions library under Vitest. ARNs of CDK-managed resources are synthesized as CloudFormation intrinsics, so tests match them with `Match.objectLike` over `Fn::GetAtt` or `Fn::Join`; only hardcoded external ARNs are matched with `Match.stringLikeRegexp`.

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| Removal policy | `DESTROY` for every stateful resource | `RETAIN` | Stacks can be torn down and rebuilt without orphaned resources blocking redeploys; point-in-time recovery protects data while a table exists. [inferred] |
| Log retention | 5 days | Never expire; longer retention | Logs are for debugging recent requests; short retention keeps CloudWatch cost near zero. [inferred] |
| Lambda architecture | ARM64 on `provided.al2023` | x86_64; managed Go runtime | ARM64 is cheaper per GB-second; `provided.al2023` is the supported runtime for Go binaries. [inferred] |
| DynamoDB billing | On-demand | Provisioned capacity | Traffic is small and bursty; on-demand costs nothing at idle and needs no capacity tuning. [inferred] |
| Sign-up and identity providers | Open self sign-up; Cognito accounts only | Invite-only sign-up with operator-created accounts; social identity providers such as Google | Open sign-up lets a new user start without an operator. One identity provider keeps each person to one account per email and needs no external provider configuration. |
| Cognito triggers | One Lambda for all triggers | One Lambda per trigger | Triggers share user-pool context and code; one function keeps permissions and deployment in one place. [inferred] |
| CI credentials | GitHub OIDC role | Stored IAM access keys | No long-lived secret to leak or rotate. |

## Open Questions & Future Decisions

### Deferred

1. Lambda memory and timeout are set per function in the stack; a shared default has not been chosen.

## References

- `../api/api-design.md` — endpoint registration and request validation
- `../workflow/workflow-design.md` — `test-infra` build order, deploy workflow
