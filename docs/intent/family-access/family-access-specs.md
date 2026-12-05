# Family & access — EARS Specs

## Getting Started

- [ ] **FAM-001**: When a signed-in caregiver who belongs to no family opens the app, the web app shall show the Get started screen offering Start a family and Join a family.
- [ ] **FAM-002**: While a signed-in caregiver belongs to a family, the web app shall not show the Get started screen.
- [ ] **FAM-003**: When a caregiver with no family submits Start a family with a valid baby name, the API shall create the family, add the caregiver to it as its admin, and add the baby, in one DynamoDB transaction.
- [ ] **FAM-004**: If a caregiver who already belongs to a family requests to start a family, then the API shall return 409 and create nothing.
- [ ] **FAM-005**: When a family is started, the API shall return 201 with the new family, including the caller's role and the first baby.

## Roles

- [ ] **FAM-010**: Each family shall have exactly one admin: the caregiver who started it.
- [ ] **FAM-011**: When a caregiver joins a family with a join code, the API shall give them the caregiver role.
- [ ] **FAM-012**: If a caregiver who is not their family's admin calls a join-code endpoint (`GET`, `POST` or `DELETE /family/code`) or the remove-caregiver endpoint, then the API shall return 403 and change nothing.

## Join Code

- [ ] **FAM-020**: When the admin requests a new join code, the API shall generate an 8-character code of letters and digits from a cryptographically secure random source, store it with an expiry 48 hours later, and return the code and its expiry with 201.
- [ ] **FAM-021**: When the admin requests a new join code while the family already has one, the API shall replace the existing code so that only the new code is valid.
- [ ] **FAM-022**: When the admin requests the current join code and an unexpired code exists, the API shall return the code and its expiry with 200.
- [ ] **FAM-023**: When the admin requests the current join code and no unexpired code exists, the API shall return 404.
- [ ] **FAM-024**: When the admin revokes the join code, the API shall delete it and return 204, whether or not a code existed.
- [ ] **FAM-025**: While the admin views the family screen, the web app shall show the current join code and its expiry, or that there is none, with actions to generate a new code and to revoke the current one.

## Joining

- [ ] **FAM-030**: When a caregiver with no family submits a join code matching an unexpired code, the API shall add the caregiver to that code's family and delete the code in one DynamoDB transaction conditioned on the code still existing, and return 200 with the family.
- [ ] **FAM-031**: If a submitted join code is not exactly 8 letters and digits, then the API shall return 400.
- [ ] **FAM-032**: If a submitted join code matches no code, or matches a code whose expiry has passed, then the API shall return 404 and add no one.
- [ ] **FAM-033**: If two caregivers submit the same join code concurrently, then the API shall add only the caregiver whose transaction deletes the code, and return 404 to the other.
- [ ] **FAM-034**: If a caregiver who already belongs to a family submits a join code, then the API shall return 409, add no one, and leave the code valid.

## Membership

- [ ] **FAM-040**: When a caregiver requests their family, the API shall return 200 with the caller's role, the family's babies, and the family's caregivers, each identified by email.
- [ ] **FAM-041**: When a caregiver who belongs to no family requests their family, the API shall return 404.
- [ ] **FAM-042**: When the admin removes a caregiver in their family, the API shall delete that caregiver's membership and return 204.
- [ ] **FAM-043**: If the admin requests to remove an email that is not a caregiver in their family, then the API shall return 404.
- [ ] **FAM-044**: If the admin requests to remove themselves, then the API shall return 409 and change nothing.
- [ ] **FAM-045**: When a removed caregiver next opens the app, the web app shall show the Get started screen.
- [ ] **FAM-046**: While any caregiver views the family screen, the web app shall list the family's babies and caregivers.
- [ ] **FAM-047**: While the admin views the family screen, the web app shall show a remove action next to each caregiver other than the admin.

## Babies

- [ ] **FAM-050**: When a caregiver adds a baby with a valid name, the API shall add the baby to the caregiver's family with no date of birth and return 201 with the baby.
- [ ] **FAM-051**: When a baby is added to a family, every caregiver in that family shall have access to it.
- [ ] **FAM-052**: When a caregiver with access to a baby submits a valid name or date of birth for it, the API shall update those fields and return 200 with the baby.
- [ ] **FAM-053**: When a caregiver submits `dateOfBirth: null` for a baby they have access to, the API shall remove the baby's date of birth.
- [ ] **FAM-054**: If a baby name is empty or longer than 40 characters after trimming surrounding whitespace, then the API shall return 400.
- [ ] **FAM-055**: The API shall store baby names with surrounding whitespace trimmed.
- [ ] **FAM-056**: If a date of birth is not a valid `YYYY-MM-DD` calendar date or is later than the current date, then the API shall return 400.
- [ ] **FAM-057**: If a caregiver adds a baby while belonging to no family, then the API shall return 404.
- [ ] **FAM-058**: If a caregiver requests to update a baby that does not exist or is not in their family, then the API shall return 404.
- [ ] **FAM-059**: While any caregiver views the family screen, the web app shall offer adding a baby by name and editing each baby's name and date of birth.
