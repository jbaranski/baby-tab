---
parent: stack
prefix: STACK-API
---

# API

## Context and Design Philosophy

The API is a REST API served by one Go Lambda behind API Gateway. Its contract is an OpenAPI document, `apps/api/openapi.yaml`, which is the source of truth: the spec changes first, a person confirms the change, and only then do the handler and the infrastructure follow. The product's designs decide which endpoints and data exist; this design decides how any endpoint is specified, implemented, exposed and stored.

## One Endpoint, Three Places

API Gateway is a plain REST API with every resource and method registered explicitly in the CDK stack — there is no `{proxy+}` catch-all. An endpoint therefore exists only when all three agree on path, method and authorization:

1. `apps/api/openapi.yaml` — the spec.
2. The Go handler in `apps/api/internal/handler/`.
3. The API Gateway resource and method in the CDK stack.

A handler that matches the spec is not reachable until the stack registers its route, and the API's own tests cannot see whether it did, so every registered route has an infra test asserting its resource, method and authorizer.

Query string parameters follow the same rule. Each parameter a handler reads is declared in the spec with its `required` flag and in the CDK method's `requestParameters` with the same flag. The handler enforces required parameters itself, returning 400. A parameter marked required in CDK is rejected at the gateway only when the method also references a request validator that validates parameters, so every method with a required parameter references one. The handler code — every read of `event.QueryStringParameters` — is the ground truth when checking that the three layers agree; the spec can drift.

When the spec and the code disagree, neither is assumed correct: a person decides which one reflects intent, and the other is changed to match.

## Service Layout

```
apps/api/
  openapi.yaml
  cmd/<name>/        Lambda entry point
  internal/
    handler/         one file per resource: parse the event, validate, call db, shape the response
    db/              one store per DynamoDB table; the only code that calls DynamoDB
```

The caller's identity comes from the Cognito ID token claims that the authorizer passes to the Lambda, never from the request body, path or query. Request and response bodies are JSON with snake_case field names, and errors are JSON objects with a single `error` message. A `GET /version` endpoint returns the commit the Lambda was built from.

Who may access what — relationships between users and the data they share — is read from DynamoDB on every request, never from token claims. A token cannot be revoked before it expires, so a relationship carried in a claim would outlive its removal. Token claims carry only the caller's identity and flags that tolerate being stale until the next token refresh.

## User Profiles

Every user has a profile item in the project's users table, keyed by `id` (their email). The Cognito event handler creates it when the user confirms sign-up, with a random 8-character display name, so a profile exists before the user's first API call. Users change their display name through `GET` and `PUT /settings`; a product adds its own per-user settings to the same item and endpoints. The API never creates a profile: if the trigger did not create one, requests that need it answer 404.

A user's email is never shown to other users. Wherever the API returns or accepts another user, it uses their display name. Display names are not unique: when an endpoint takes a display name to identify another user and more than one user in the caller's scope has it, the endpoint returns 409 rather than guess.

## DynamoDB Conventions

Table names are hardcoded constants in Go and in CDK. Attribute names are consistent across tables:

| Attribute | Meaning |
|---|---|
| `created_at` | ISO 8601 timestamp, set once at creation |
| `updated_at` | ISO 8601 timestamp, set on every write |
| `expires_at` | epoch seconds (Number); the table's TTL attribute |
| `id` | where a table is partitioned by user, the partition key, holding the user's email |
| `<relationship>_id` | a second user's email used as a sort key in a user-partitioned table (e.g. `friend_id`) |

Short-lived records, such as invite codes, live in one ephemeral table and expire through its `expires_at` TTL. DynamoDB deletes expired items lazily, sometimes days late, so code reading an item with `expires_at` treats it as absent once that time has passed, and a record consumed by an action (an accepted invite code) is deleted in the same transaction as the action's writes. Tables partitioned by something other than the user name their keys in the product's storage design.

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| Source of truth for the API | `openapi.yaml`, changed first and confirmed by a person | Code-first with a generated spec | The spec is the contract the frontend and infrastructure depend on; confirming it before code puts the human check on the interface rather than on an implementation. |
| Route registration | Explicit API Gateway resource and method per endpoint | `{proxy+}` catch-all routed in the Lambda | Explicit routes let the gateway apply the authorizer and request validation per method and reject unknown paths before the Lambda runs. The cost — three places to keep in step — is covered by infra tests on every route. |
| Code layout | `handler/` per resource, `db/` per table | Handlers calling DynamoDB directly | Isolating DynamoDB access gives handlers a mockable store interface and keeps all query and key logic in one place per table. |
| Caller identity | Authorizer-supplied token claims | A user identifier in the request | A request-supplied identity would let any signed-in user act as another. |
| Authorization relationships | Read from DynamoDB on every request | Carried in ID token claims added by the pre-token-generation trigger | ID tokens are valid for up to a day and cannot be revoked; a removed relationship would keep working until the token expires, and a new one would need a forced token refresh. The DynamoDB reads cost single-digit milliseconds and a fraction of a cent per thousand requests. |
| Identifying other users | Display name, chosen by the user, starting as a random code | Email address; a unique username | Email is private and should not be revealed to other users. Unique usernames need a claim-and-release mechanism; non-unique display names with a 409 on ambiguity cover the rare collision without one. |
| Short-lived records | One ephemeral table with TTL | A TTL attribute on each feature's table; scheduled cleanup jobs | One table with DynamoDB TTL deletes expired items at no cost and keeps expiring data out of long-lived tables. |

## Open Questions & Future Decisions

### Deferred

1. Generating a typed frontend client from `openapi.yaml`.

## References

- `../infra/infra-design.md` — API Gateway, request validator and authorizer
- `../stack-design.md` — principles
