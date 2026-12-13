# API — EARS Specs

## Contract

- [ ] **STACK-API-001**: `apps/api/openapi.yaml` shall describe every API endpoint's path, method, parameters, request body, responses and authorization.
- [ ] **STACK-API-002**: When an endpoint or parameter is added or changed, `apps/api/openapi.yaml` shall be updated and confirmed by a person before the handler or CDK code is changed.
- [ ] **STACK-API-003**: If the Go handler code and `apps/api/openapi.yaml` disagree about an endpoint's behavior, then a person shall decide which is correct before either is changed to match the other.

## Endpoint Registration

- [ ] **STACK-API-010**: Each API endpoint shall be implemented in a Go handler under `apps/api/internal/handler/` and registered as an explicit API Gateway resource and method in the CDK stack, with the path, method and authorization given in `apps/api/openapi.yaml`.
- [ ] **STACK-API-011**: Each API Gateway method registered in the CDK stack shall have an infra test asserting its resource path, HTTP method and authorizer.
- [ ] **STACK-API-012**: Each query string parameter read by an API handler shall be declared in `apps/api/openapi.yaml` (`in: query`) with a `required` flag.
- [ ] **STACK-API-013**: Each query string parameter read by an API handler shall be declared in its CDK method's `requestParameters` as `method.request.querystring.<name>` with the same required flag as in `apps/api/openapi.yaml`.
- [ ] **STACK-API-014**: When a required query string parameter is missing or invalid, the API handler shall return HTTP 400.
- [ ] **STACK-API-015**: Each CDK API method that declares a required query string parameter shall reference a request validator with `validateRequestParameters` enabled.

## Service Layout

- [ ] **STACK-API-020**: The HTTP API shall be served by a single Go Lambda built from `apps/api`.
- [ ] **STACK-API-021**: Background work shall run in separate Go modules under `apps/jobs/`, each triggered by an event source (SQS, EventBridge, a DynamoDB Stream, or a Cognito trigger) and never invoked by the API Lambda or by another job.
- [ ] **STACK-API-022**: `apps/api` shall keep request parsing, validation and response shaping in `internal/handler/`, one file per resource.
- [ ] **STACK-API-023**: `apps/api` shall perform all DynamoDB access through `internal/db/`, one store per table, and code in `internal/handler/` shall not call DynamoDB directly.
- [ ] **STACK-API-024**: The API shall identify the caller only from the Cognito ID token claims supplied by the API Gateway authorizer, never from the request body, path or query string.
- [ ] **STACK-API-025**: When an API handler returns an error status, the response body shall be a JSON object of the form `{"code": "<snake_case_code>", "error": "<message>"}`.
- [ ] **STACK-API-026**: When the API receives `GET /version`, it shall return the git commit hash stamped into the API Lambda at build time.
- [ ] **STACK-API-027**: API request and response bodies shall be JSON objects whose field names are snake_case.

## User Profiles

- [ ] **STACK-API-040**: Each user shall have one profile item in the project's users table with partition key `id` holding the user's email and a `display_name` attribute.
- [ ] **STACK-API-041**: When a user confirms sign-up, the Cognito event handler shall create the user's profile item with a `display_name` of 8 random letters and digits from a cryptographically secure source, conditioned on no profile item existing for that email.
- [ ] **STACK-API-042**: When a user requests `GET /settings`, the API shall return 200 with the user's `display_name`.
- [ ] **STACK-API-043**: When a user sends `PUT /settings` with a `display_name` of 1 to 12 letters and digits, the API shall store it as the user's display name and return 204.
- [ ] **STACK-API-044**: If a user sends `PUT /settings` with a `display_name` that is empty, longer than 12 characters, or contains characters other than letters and digits, then the API shall return 400 with code `invalid_display_name` and change nothing.
- [ ] **STACK-API-045**: The API shall identify users other than the caller by display name in every request and response, and shall never return another user's email.
- [ ] **STACK-API-046**: If an endpoint identifies another user by display name and more than one user in the caller's scope has that display name, then the API shall return 409 and change nothing.
- [ ] **STACK-API-047**: The API shall not create user profile items.
- [ ] **STACK-API-048**: If `GET` or `PUT /settings` finds no profile item for the caller, then the API shall return 404 with code `profile_not_found`.
- [ ] **STACK-API-049**: The API shall determine which data a caller may access from DynamoDB on every request, never from ID token claims other than the caller's identity.

## DynamoDB Conventions

- [ ] **STACK-API-030**: DynamoDB table names shall be string constants in Go code and in the CDK stack, never read from environment variables.
- [ ] **STACK-API-031**: Each DynamoDB item written by the stack's Lambdas shall carry `created_at`, an ISO 8601 timestamp set when the item is created and never changed.
- [ ] **STACK-API-032**: Each DynamoDB item written by the stack's Lambdas shall carry `updated_at`, an ISO 8601 timestamp set on every write.
- [ ] **STACK-API-033**: Where a DynamoDB item expires, it shall carry `expires_at` as epoch seconds (Number), and its table's TTL attribute shall be `expires_at`.
- [ ] **STACK-API-034**: Where a DynamoDB table is partitioned by user, its partition key shall be `id`, holding the user's email address.
- [ ] **STACK-API-035**: Where a user-partitioned DynamoDB table needs a second user's email as its sort key, the sort key shall be named `<relationship>_id` (for example `friend_id`).
- [ ] **STACK-API-036**: Short-lived records (such as invite codes) shall be stored in a single ephemeral DynamoDB table and expire through its `expires_at` TTL.
- [ ] **STACK-API-037**: When code reads a DynamoDB item whose `expires_at` is in the past, it shall treat the item as absent.
- [ ] **STACK-API-038**: When an action consumes a short-lived record (such as accepting an invite code), the record's deletion and the action's writes shall be one DynamoDB transaction conditioned on the record still existing.

## REST Conventions

- [ ] **STACK-API-050**: API paths shall name collections with plural nouns, place each item beneath its collection (`/<collection>/{id}`), name singleton resources with singular nouns, and contain no verbs.
- [ ] **STACK-API-051**: API request bodies shall not carry a field that selects an operation (such as `action`).
- [ ] **STACK-API-052**: Each `PUT` endpoint shall require every writable field of its resource and replace the whole resource.
- [ ] **STACK-API-053**: Each `PATCH` endpoint shall change only the fields present in the request and leave omitted fields unchanged.
- [ ] **STACK-API-054**: When a `POST` creates a resource, the API shall return 201 with the created resource, and, when the created resource has its own path that differs from the request path and answers `GET`, a `Location` header holding that path.
- [ ] **STACK-API-055**: When a `PUT` or `DELETE` succeeds, the API shall return 204 with no body, and a `DELETE` of something already absent or inactive shall also succeed where the endpoint's spec says it is idempotent.
- [ ] **STACK-API-056**: If a request body is not valid JSON, lacks a required field, has an unknown field, or has a field of the wrong type, then the API shall return 400 with code `invalid_request_body`.
- [ ] **STACK-API-061**: If a request field or path parameter has a value that fails its format or length rule, then the API shall return 400 with code `invalid_<field>`, where `<field>` names the field in snake_case (for example `invalid_display_name`).
- [ ] **STACK-API-057**: If a well-formed request body refers to something that does not exist or is no longer valid (such as an unknown or expired code), then the API shall return 422, reserving 404 for a resource named by the path that does not exist or is not visible to the caller.
- [ ] **STACK-API-058**: If an endpoint other than `/settings` needs the caller's profile item and none exists, then the API shall return 500 with code `profile_missing` and log an error naming the caller.
- [ ] **STACK-API-059**: Each error response in `apps/api/openapi.yaml` shall list, as an `enum`, every `code` value the endpoint can return with that status.
- [ ] **STACK-API-060**: Error `code` values shall be stable snake_case identifiers; changing an existing code's meaning or removing it is a breaking API change.
