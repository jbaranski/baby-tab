# Family & access — EARS Specs

## Getting Started

- [ ] **FAM-001**: When a signed-in caregiver who belongs to no family opens the app, the web app shall show the Get started screen offering Start a family and Join a family.
- [ ] **FAM-002**: While a signed-in caregiver belongs to a family, the web app shall not show the Get started screen.
- [ ] **FAM-003**: When a caregiver with no family submits Start a family with a valid family name and a valid baby name, the API shall create the family with that name, add the caregiver to it as its admin, and add the baby, in one DynamoDB transaction.
- [ ] **FAM-004**: If a caregiver who already belongs to a family requests to start a family, then the API shall return 409 with code `already_in_family` and create nothing.
- [ ] **FAM-005**: When a family is started, the API shall return 201 with the new family, including its name, the caller's role and the first baby.

## Roles

- [ ] **FAM-010**: Each family shall have exactly one admin: the caregiver who started it.
- [ ] **FAM-011**: When a caregiver joins a family with a join code, the API shall give them the caregiver role.
- [ ] **FAM-012**: If a caregiver who is not their family's admin calls a join-code endpoint (`GET`, `POST` or `DELETE /family/code`), the remove-caregiver endpoint (`DELETE /family/caregivers/{displayName}`), or the add-baby endpoint (`POST /family/babies`), then the API shall return 403 with code `not_admin` and change nothing.

## Join Code

- [ ] **FAM-020**: When the admin requests a new join code, the API shall generate an 8-character code of letters and digits from a cryptographically secure random source, store it with an expiry 48 hours later, and return the code and its expiry with 201.
- [ ] **FAM-021**: When the admin requests a new join code while the family already has one, the API shall replace the existing code so that only the new code is valid.
- [ ] **FAM-022**: When the admin requests the current join code and an unexpired code exists, the API shall return the code and its expiry with 200.
- [ ] **FAM-023**: When the admin requests the current join code and no unexpired code exists, the API shall return 404 with code `join_code_not_found`.
- [ ] **FAM-024**: When the admin revokes the join code, the API shall delete it and return 204, whether or not a code existed.
- [ ] **FAM-025**: While the admin views the family screen, the web app shall show the current join code and its expiry, or that there is none, with actions to generate a new code and to revoke the current one.

## Joining

- [ ] **FAM-030**: When a caregiver with no family submits a join code matching an unexpired code, the API shall add the caregiver to that code's family and delete the code in one DynamoDB transaction conditioned on the code still existing, and return 201 with the family.
- [ ] **FAM-031**: If a submitted join code is not exactly 8 letters and digits, then the API shall return 400 with code `invalid_join_code_format`.
- [ ] **FAM-032**: If a submitted join code matches no code, or matches a code whose expiry has passed, then the API shall return 422 with code `join_code_invalid` and add no one.
- [ ] **FAM-033**: If two caregivers submit the same join code concurrently, then the API shall add only the caregiver whose transaction deletes the code, and return 422 with code `join_code_invalid` to the other.
- [ ] **FAM-034**: If a caregiver who already belongs to a family submits a join code, then the API shall return 409 with code `already_in_family`, add no one, and leave the code valid.
- [ ] **FAM-035**: When a caregiver whose membership is inactive joins a family with a valid join code, the API shall make them an active caregiver in that family.

## Membership

- [ ] **FAM-040**: When a caregiver requests their family, the API shall return 200 with the family's name, the caller's role, the family's babies in the order they were added, and the family's caregivers identified by display name with the admin first and the rest ordered by display name, and without any caregiver's email.
- [ ] **FAM-041**: When a caregiver who belongs to no family requests their family, the API shall return 404 with code `family_not_found`.
- [ ] **FAM-042**: When the admin requests to remove the display name of exactly one active caregiver in their family other than themselves, the API shall mark that caregiver's membership inactive, keeping its email and display name, and return 204.
- [ ] **FAM-043**: If the admin requests to remove a display name that no active caregiver in their family has, then the API shall return 404 with code `caregiver_not_found`.
- [ ] **FAM-044**: If the admin requests to remove their own display name, then the API shall return 409 with code `cannot_remove_admin` and change nothing.
- [ ] **FAM-045**: When a removed caregiver next opens the app, the web app shall show the Get started screen.
- [ ] **FAM-046**: While any caregiver views the family screen, the web app shall show the family's name and list its babies and its caregivers by display name, with the admin marked.
- [ ] **FAM-047**: While the admin views the family screen, the web app shall show a remove action next to each caregiver other than the admin.
- [ ] **FAM-048**: If the admin requests to remove a display name that more than one active caregiver in their family has, then the API shall return 409 with code `display_name_ambiguous` and remove no one.
- [ ] **FAM-049**: When the admin removes a caregiver, the API shall not change the caregiver's Cognito account.
- [ ] **FAM-063**: While a caregiver's membership is inactive and they have no active membership, the API and web app shall treat them as belonging to no family, and shall exclude them from the family's caregiver list and from display-name matching for removal.

## Babies

- [ ] **FAM-050**: When the admin adds a baby with a valid name, the API shall add the baby to the caregiver's family with no date of birth and return 201 with the baby and `Location: /family/babies/{babyId}`.
- [ ] **FAM-051**: When a baby is added to a family, every caregiver in that family shall have access to it.
- [ ] **FAM-052**: When a caregiver of any role submits a valid name or date of birth for a baby in their family, the API shall update those fields and return 200 with the baby.
- [ ] **FAM-053**: When a caregiver of any role submits `date_of_birth: null` for a baby in their family, the API shall remove the baby's date of birth.
- [ ] **FAM-054**: If a submitted family name is empty or longer than 40 Unicode characters after trimming surrounding whitespace, then the API shall return 400 with code `invalid_family_name` and change nothing.
- [ ] **FAM-064**: If a submitted baby name (`baby_name` when starting a family, `name` when adding or editing a baby) is empty or longer than 40 Unicode characters after trimming surrounding whitespace, then the API shall return 400 with code `invalid_baby_name` and change nothing.
- [ ] **FAM-055**: The API shall store family names and baby names with surrounding whitespace trimmed.
- [ ] **FAM-056**: If a date of birth is not a valid `YYYY-MM-DD` calendar date or is later than one day after the current UTC date, then the API shall return 400 with code `invalid_date_of_birth` and change nothing.
- [ ] **FAM-057**: If a caregiver adds a baby while belonging to no family, then the API shall return 404 with code `family_not_found`.
- [ ] **FAM-058**: If a caregiver of any role requests to update a baby that does not exist or is not in their family, then the API shall return 404 with code `baby_not_found`.
- [ ] **FAM-065**: When a caregiver requests a baby in their family that their membership's baby access includes, the API shall return 200 with the baby's ID, name and date of birth.
- [ ] **FAM-066**: If a request to edit a baby contains no fields, or a field other than `name` and `date_of_birth`, then the API shall return 400 with code `invalid_request_body` and change nothing.
- [ ] **FAM-059**: While any caregiver views the family screen, the web app shall offer renaming the family and editing each baby's name and date of birth.
- [ ] **FAM-060**: When a caregiver of any role submits a valid family name, the API shall rename the family and return 200 with the family.
- [ ] **FAM-061**: While a caregiver who is not the admin views the family screen, the web app shall not show add-baby, join-code or remove-caregiver actions.
- [ ] **FAM-062**: While the admin views the family screen, the web app shall offer adding a baby by name.
