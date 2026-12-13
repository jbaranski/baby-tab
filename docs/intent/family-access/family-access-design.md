---
parent: high-level-design
prefix: FAM
---

# Family & access

## Context and Design Philosophy

Family & access covers how a caregiver gets from a new account to logging for a baby: signing up, starting a family or joining one with a code, adding babies, and the few controls a family's admin has over who belongs. It implements the HLD's tenancy model: a **family** is the tenant, a family has one or more **babies**, and **caregivers** each have their own sign-in and belong to one family. Every caregiver in a family has access to all of its babies.

The design follows the HLD tenet *Fast entry over complete entry*: starting a family asks only for a family name and the first baby's name, and every other detail is added later. It is also deliberately small in its controls: one admin per family, who adds babies, manages the join code and removes caregivers; everything else is open to every caregiver.

Sign-up, sign-in, user profiles and display names, and the API and storage conventions come from the stack (`STACK-INFRA-030`–`035`, `STACK-WEB-010`–`012`, `STACK-API-*`). Caregivers see each other by display name (`STACK-API-040`–`046`), never by email. The storage keys for families, caregivers and babies, and the per-baby authorization check made on every request, belong to the Platform design.

## Getting Started

Anyone can create an account through the Cognito hosted UI. After signing in, a caregiver who does not yet belong to a family sees a **Get started** screen with two choices:

- **Start a family** — enter a family name and the first baby's name. This creates the family, makes the caregiver its admin, and adds the baby, in one step.
- **Join a family** — enter a join code given by the family's admin. This adds the caregiver to that family.

A caregiver who belongs to a family never sees the Get started screen; a caregiver who is removed from their family sees it again on their next visit.

```
┌───────────────────────────────┐
│ Get started                   │
├───────────────────────────────┤
│ Start a family                │
│ Family name [____________]    │
│ Baby's name [____________]    │
│ [Start]                       │
├───────────────────────────────┤
│ Join a family                 │
│ Join code   [________]        │
│ [Join]                        │
└───────────────────────────────┘
```

## Roles

| Role | Who | Can |
|---|---|---|
| Admin | The caregiver who started the family; exactly one per family | Everything a caregiver can, plus add babies, manage the join code, and remove caregivers |
| Caregiver | Everyone who joined with a code | See the family's babies and caregivers, rename the family, edit babies' names and dates of birth, and log and view entries for every baby |

The admin cannot be removed, and there is no way to promote another caregiver to admin.

## Removing a Caregiver

The admin removes a caregiver by display name. Removal marks the caregiver's membership **inactive**; the record, with the caregiver's email and display name, stays, so entries they logged still show who logged them. Removal does not touch the caregiver's Cognito account: they can still sign in, and the app treats them as belonging to no family, so they see the Get started screen and can start a family or join one with a new code. Joining a family with a code makes them active in that family again.

Throughout this design, "belongs to a family" and "caregivers in the family" mean active caregivers. The family screen lists active caregivers only, and removal by display name matches active caregivers only.

## Join Code

The join code is how a new caregiver gets into a family, and works the way the admin would share a short code by text or out loud:

- Only the admin can generate, view and revoke it. A family has at most one join code at a time; generating a new one replaces the old one.
- A code is 8 characters, letters and digits, generated with a cryptographically secure random source.
- A code expires 48 hours after it is generated.
- A code is single-use: when a caregiver joins with it, the code is deleted in the same transaction that adds them, so two people entering the same code at once cannot both join. The admin generates a new code for each new caregiver.
- Codes are stored in the stack's ephemeral table (`STACK-API-036`–`038`).

A caregiver who already belongs to a family cannot join another one.

## Family and Babies

A family has a **name**, set when it is started and changeable by any caregiver.

A baby's profile is a **name**, required, and a **date of birth**, optional and added whenever it is known. The admin adds the first baby when starting the family and adds any later babies — a rare event (a new sibling) that does not need to be open to every caregiver. Adding a baby asks only for the name; any caregiver can then edit the baby's name and date of birth. Every caregiver in the family has access to a new baby as soon as it is added.

- Family name and baby name: 1–40 Unicode characters after trimming surrounding whitespace.
- Date of birth: a calendar date (`YYYY-MM-DD`), no later than one day after the current UTC date (so a caregiver ahead of UTC can enter today's local date), and removable once set.
- Order: babies in the order they were added; caregivers with the admin first, then by display name.

## Family Screen

Every caregiver can open the family screen, which shows the family's name and lists its babies and its caregivers by display name, with the admin marked. From it, any caregiver can rename the family and edit each baby's name and date of birth. The admin additionally sees an action to add a baby; the join code section — the current code and when it expires, with actions to generate a new code or revoke the current one; and a remove action next to each caregiver other than themselves.

## API

The caller is identified by their email from the Cognito ID token (`STACK-API-024`), which is also the caregiver's ID in storage (`STACK-API-034`); other caregivers appear only by display name (`STACK-API-045`). All errors use the stack's error body (`STACK-API-025`).

| Endpoint | Method | Who | Request | Success | Errors (status `code`) |
|---|---|---|---|---|---|
| `/family` | GET | Any signed-in user | — | 200: the caller's family — its name, the caller's role, the babies, and the caregivers by display name with the admin marked | 404 `family_not_found` |
| `/family` | POST | A user with no family | `{ "name", "baby_name" }` | 201: the new family | 400 `invalid_request_body`, `invalid_family_name`, `invalid_baby_name`; 409 `already_in_family`; 500 `profile_missing` |
| `/family` | PATCH | Any caregiver | `{ "name" }` | 200: the family | 400 `invalid_request_body`, `invalid_family_name`; 404 `family_not_found` |
| `/family/caregivers` | POST | A user with no family | `{ "code" }` | 201: the joined family | 400 `invalid_request_body`, `invalid_join_code_format`; 409 `already_in_family`; 422 `join_code_invalid` (unknown or expired); 500 `profile_missing` |
| `/family/caregivers/{displayName}` | DELETE | Admin | — | 204: the caregiver is marked inactive | 400 `invalid_display_name`; 403 `not_admin`; 404 `family_not_found`, `caregiver_not_found`; 409 `cannot_remove_admin`, `display_name_ambiguous` |
| `/family/code` | GET | Admin | — | 200: `{ "code", "expires_at" }` | 403 `not_admin`; 404 `family_not_found`, `join_code_not_found` |
| `/family/code` | POST | Admin | — | 201: `{ "code", "expires_at" }`, replacing any existing code | 403 `not_admin`; 404 `family_not_found`; 409 `join_code_changed` |
| `/family/code` | DELETE | Admin | — | 204, whether or not a code existed | 403 `not_admin`; 404 `family_not_found`; 409 `join_code_changed` |
| `/family/babies` | POST | Admin | `{ "name" }` | 201: the new baby, `Location: /family/babies/{babyId}` | 400 `invalid_request_body`, `invalid_baby_name`; 403 `not_admin`; 404 `family_not_found` |
| `/family/babies/{babyId}` | GET | Any caregiver with access to the baby | — | 200: the baby | 404 `family_not_found`, `baby_not_found` |
| `/family/babies/{babyId}` | PATCH | Any caregiver with access to the baby | `{ "name"?, "date_of_birth"? }` (`date_of_birth: null` clears it) | 200: the updated baby | 400 `invalid_request_body` (no fields, or an unknown field), `invalid_baby_name`, `invalid_date_of_birth`; 404 `family_not_found`, `baby_not_found` |

Every response may also carry 401 `unauthorized` and 429 `rate_limited` from API Gateway, and 500 `internal_error`.

Every endpoint requires the Cognito authorizer. The family returned by `GET /family` lists only the caller's own family; a baby outside the caller's family is reported as not found, never as forbidden, so its existence is not revealed.

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| How a caregiver joins | Signs up, then enters a join code from the admin | Invite link sent through a messaging app; email invite sent by the app through SES | A short code can be texted or read aloud, needs no email infrastructure, and reuses the stack's ephemeral-code pattern. A link offers one fewer step but carries the same secret in a form that is easy to forward; email needs SES, domain verification, and lands in spam. |
| Join code lifetime and use | 48-hour expiry, single-use, one current code per family, replaced on regeneration | Long-lived reusable family code | Anyone holding a reusable code could join at any time; single-use with a short expiry limits a leaked code to one join within two days. The cost is generating a code per caregiver, which is rare. |
| Roles | One admin (the creator) who adds babies, manages the join code and removes caregivers; everything else open to every caregiver | Several admins with promotion; all caregivers equal | Removing people, controlling entry and adding babies are rare actions a family wants in one person's hands; everything else caregivers do is logging. All-equal would let any caregiver remove a parent; multiple admins add promotion, demotion and last-admin rules for no current need. |
| Who manages babies | Admin adds babies; any caregiver edits a baby's name and date of birth | Admin-only editing; any caregiver adding babies | Adding a baby is rare and changes who the family tracks, so it stays with the admin. Filling in a date of birth or fixing a name is routine, non-destructive, and best done by whoever knows it. Deleting a baby is not offered. |
| Families per caregiver | One | Several, with a family switcher | One family covers parents and most helpers; storing membership so several can be allowed later keeps the extension open without building a switcher now. |
| Profile at setup | Family name and baby name; date of birth optional, added later | Name and date of birth required; also birth weight, sex and photo | Parents may set up the app before the birth or not have every detail at hand. Asking only for a name gets them logging immediately, per *Fast entry over complete entry*. |
| Where the family is created | An explicit API call from the Get started screen | Cognito post-confirmation trigger creating a family for every new account | A new account may be joining an existing family; creating a family at sign-up would leave joiners with an empty family to discard. |
| Caregiver identifier | Email address from the ID token in storage; display name everywhere caregivers see each other | Cognito `sub`; showing emails | Matches the stack's user-identifier and display-name conventions (`STACK-API-034`, `STACK-API-045`). Email changes are not supported; see Deferred. |
| Removing a caregiver | Mark the membership inactive, keeping email and display name | Delete the membership | Entries the caregiver logged must still show who logged them (the HLD's soft-deletion decision). |
| Unauthorized baby access | 404 | 403 | A 403 would confirm that a baby ID exists in another family. |

## Open Questions & Future Decisions

### Deferred

1. A caregiver leaving a family on their own.
2. Deleting a baby.
3. Transferring the admin role, or a family with more than one admin.
4. Belonging to more than one family, with a family switcher.
5. Limiting a caregiver to specific babies (planned addition per the HLD).
6. More baby profile fields (birth weight, sex, photo).
7. Changing a caregiver's email address, which would detach them from their family while email is the caregiver identifier.

## References

- `docs/high-level-design.md` — *Families, babies, and caregivers*; Key Design Decisions
- `docs/intent/stack/` — sign-up and sign-in (`STACK-INFRA`, `STACK-WEB`), user profiles and display names, API and storage conventions (`STACK-API`)
- Platform design (not yet written) — storage keys and the per-baby authorization check
