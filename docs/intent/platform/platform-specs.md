# Platform — EARS Specs

## Tables

- [ ] **PLAT-001**: The stack shall define the DynamoDB tables `BabyTabUsers` (partition key `id`), `BabyTabFamilies` (partition key `id`), `BabyTabCaregivers` (partition key `family_id`, sort key `caregiver_id`), `BabyTabBabies` (partition key `family_id`, sort key `id`) and `BabyTabEphemeral` (partition key `code`, TTL attribute `expires_at`).
- [ ] **PLAT-003**: When the API creates a family or a baby, it shall assign it a random UUID as its ID.
- [ ] **PLAT-004**: Each `BabyTabCaregivers` item shall carry `role` (`admin` or `caregiver`), `status` (`active` or `inactive`) and `baby_access`.
- [ ] **PLAT-005**: When the API creates or reactivates a membership, it shall set `baby_access` to `all`.
- [ ] **PLAT-006**: While a caregiver has an active membership, their `BabyTabUsers` profile shall carry that membership's family ID as `family_id`; while they have none, the profile shall have no `family_id`.
- [ ] **PLAT-007**: When the API writes `family_id` to a `BabyTabUsers` profile, the write shall be conditioned on the profile existing and having no `family_id`.
- [ ] **PLAT-008**: The API shall not delete items from `BabyTabUsers`, `BabyTabFamilies`, `BabyTabCaregivers` or `BabyTabBabies`.

## Authorization

- [ ] **PLAT-010**: Before any other read or write in a family-scoped request, the API shall determine the caller's family from the `family_id` on the caller's `BabyTabUsers` profile and confirm the caller's `BabyTabCaregivers` membership in that family is `active`.
- [ ] **PLAT-011**: If a family-scoped request's caller has no `family_id`, or has no active membership in that family, then the API shall return 404 with code `family_not_found`.
- [ ] **PLAT-012**: When a family-scoped request reads or writes family data, the API shall key it by the `family_id` from the caller's profile, never by a family ID supplied in the request.
- [ ] **PLAT-013**: Before a baby-scoped request reads or writes a baby's data, the API shall confirm the baby exists in `BabyTabBabies` under the caller's family and that the caller's membership `baby_access` includes it, where `all` includes every baby in the family.
- [ ] **PLAT-014**: If a baby-scoped request names a baby that does not exist in the caller's family or that the caller's `baby_access` does not include, then the API shall return 404 with code `baby_not_found`.
- [ ] **PLAT-015**: If an admin-only request's caller has an active membership whose `role` is not `admin`, then the API shall return 403 with code `not_admin` and change nothing.
- [ ] **PLAT-016**: The API shall perform the family, baby and role checks through one authorization function called at the start of every family-scoped handler.

## Multi-item Writes

- [ ] **PLAT-020**: When a family is started, the API shall, in one DynamoDB transaction, set `family_id` on the caller's profile, put the family with `admin_id` set to the caller's email, put the caller's membership with role `admin` and status `active`, and put the first baby.
- [ ] **PLAT-021**: When a caregiver joins with a join code, the API shall, in one DynamoDB transaction, delete the code conditioned on it existing with `expires_at` in the future, remove `join_code` from the code's family conditioned on it equalling the code, set `family_id` on the caller's profile, and put the caller's membership in the code's family with role `caregiver` and status `active`, overwriting any inactive membership the caller has in that family.
- [ ] **PLAT-022**: If a join transaction is cancelled because the code condition failed, then the API shall return 422 with code `join_code_invalid`; if it is cancelled only because the caller's profile already has a `family_id`, then the API shall return 409 with code `already_in_family`.
- [ ] **PLAT-023**: When the admin removes a caregiver, the API shall, in one DynamoDB transaction, set the membership's `status` to `inactive` conditioned on it being active with role `caregiver`, and remove `family_id` from that caregiver's profile conditioned on it equalling the family's ID.
- [ ] **PLAT-024**: When the admin generates a join code, the API shall, in one DynamoDB transaction, delete the code named by the family's `join_code`, if any, put the new code conditioned on no item with that code existing, and set the family's `join_code` to the new code conditioned on `join_code` still holding the value read before the transaction (or being absent).
- [ ] **PLAT-026**: When the admin revokes the join code, the API shall, in one DynamoDB transaction, delete the code named by the family's `join_code` and remove the family's `join_code`, conditioned on `join_code` still holding the value read before the transaction.
- [ ] **PLAT-027**: When the admin requests the current join code, the API shall read the family's `join_code` with a strongly consistent read and the code's `BabyTabEphemeral` item, and treat the code as absent if either is missing or `expires_at` has passed.
- [ ] **PLAT-028**: If a join-code generate or revoke transaction is cancelled because the family's `join_code` changed, then the API shall return 409 with code `join_code_changed` and change nothing.
- [ ] **PLAT-025**: If a start-family transaction is cancelled because the caller's profile already has a `family_id`, then the API shall return 409 with code `already_in_family`.
- [ ] **PLAT-029**: If a start-family or join transaction is cancelled because the caller has no `BabyTabUsers` profile, then the API shall return 500 with code `profile_missing` (`STACK-API-058`).
