# Infra — EARS Specs

## CDK App

- [ ] **STACK-INFRA-001**: All AWS resources shall be declared in a single CDK TypeScript app in `infra/`, deployed as one stack.
- [ ] **STACK-INFRA-002**: The CDK app shall read the account, region and the project's deployment values (domain, certificate ARN, hosted zone ID, Cognito callback URLs) from environment variables, loading `infra/.env` through `dotenv` when present.
- [ ] **STACK-INFRA-003**: Where `AWS_REGION` is unset, the CDK app shall deploy to `us-east-1`.
- [ ] **STACK-INFRA-004**: If `AWS_ACCOUNT_ID` is unset, then the CDK app shall fail before synthesis with an error naming `AWS_ACCOUNT_ID`.
- [ ] **STACK-INFRA-005**: The CDK app shall tag every resource with `Project` (the project's name) and `ManagedBy: cdk`.

## Resource Defaults

- [ ] **STACK-INFRA-010**: Every stateful resource in the stack (DynamoDB tables, the Cognito user pool, log groups, queues) shall use `RemovalPolicy.DESTROY`.
- [ ] **STACK-INFRA-011**: Every DynamoDB table in the stack shall use on-demand (`PAY_PER_REQUEST`) billing.
- [ ] **STACK-INFRA-012**: Every DynamoDB table in the stack shall have point-in-time recovery enabled.
- [ ] **STACK-INFRA-013**: Every Lambda function in the stack shall use the `provided.al2023` runtime on the ARM64 architecture, with code from its module's `dist/bootstrap`.
- [ ] **STACK-INFRA-014**: Every Lambda function in the stack shall have X-Ray tracing disabled.
- [ ] **STACK-INFRA-015**: Every Lambda function's log group in the stack shall have 5-day retention.
- [ ] **STACK-INFRA-016**: Every IAM policy statement in the stack shall list exact actions, with no action wildcards.
- [ ] **STACK-INFRA-017**: Every IAM policy statement in the stack shall name exact resource ARNs, except where referencing a construct's ARN would create a CDK dependency cycle, in which case the statement shall be scoped by account and region pseudo-parameters and carry a comment explaining the cycle.

## API Gateway

- [ ] **STACK-INFRA-020**: The API shall be an API Gateway REST API with a `prod` stage that sets stage-level throttling burst and rate limits.
- [ ] **STACK-INFRA-021**: Every API Gateway method shall use the Cognito user pool authorizer reading the `Authorization` header, except methods that `apps/api/openapi.yaml` marks as public.
- [ ] **STACK-INFRA-022**: The stack shall define one request validator with `validateRequestParameters` enabled, shared by every method that has a required query string parameter.
- [ ] **STACK-INFRA-023**: The API's CORS preflight shall allow only the app's origin and `http://localhost:4200`.
- [ ] **STACK-INFRA-024**: The API's 4XX and 5XX gateway responses shall include the same CORS headers as successful responses.
- [ ] **STACK-INFRA-025**: The API's gateway responses shall return the stack's error body (`code` and `error`), with code `unauthorized` for `UNAUTHORIZED`, `rate_limited` for `THROTTLED`, `invalid_parameters` for `BAD_REQUEST_PARAMETERS`, `invalid_request_body` for `BAD_REQUEST_BODY`, `not_found` for `RESOURCE_NOT_FOUND` and `MISSING_AUTHENTICATION_TOKEN`, and `internal_error` for `DEFAULT_5XX`.
- [ ] **STACK-INFRA-026**: The API's `MISSING_AUTHENTICATION_TOKEN` gateway response (returned by API Gateway for a path or method that is not registered) shall use status 404.

## Cognito

- [ ] **STACK-INFRA-030**: The Cognito user pool shall use email as its case-insensitive sign-in alias, auto-verify email, and recover accounts by email only.
- [ ] **STACK-INFRA-031**: The Cognito app client shall have no client secret and shall use the OAuth authorization code grant with the `openid`, `email` and `profile` scopes.
- [ ] **STACK-INFRA-032**: The Cognito hosted UI shall be served on a custom domain under the project's domain.
- [ ] **STACK-INFRA-033**: Every Cognito user pool trigger shall be handled by the single Go Lambda built from `apps/jobs/cognito-event-handler`.
- [ ] **STACK-INFRA-034**: The Cognito user pool shall allow self sign-up through the hosted UI.
- [ ] **STACK-INFRA-035**: The Cognito app client shall support only the Cognito user pool as identity provider.

## Infra Tests

- [ ] **STACK-INFRA-040**: The infra tests shall synthesize the stack and assert on the template with the CDK assertions library, run by Vitest.
- [ ] **STACK-INFRA-041**: When an infra test asserts on the ARN of a CDK-managed resource, it shall match it with `Match.objectLike` over `Fn::GetAtt` or `Fn::Join`.
- [ ] **STACK-INFRA-042**: The infra tests shall use `Match.stringLikeRegexp` only for hardcoded ARNs of resources outside the stack.
