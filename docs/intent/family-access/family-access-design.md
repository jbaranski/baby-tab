---
parent: high-level-design
prefix: FAM
---

# Family & access

## Context and Design Philosophy

Family & access covers how a caregiver gets from a new account to logging for a baby: signing up, starting a family or joining one with a code, adding babies, and the few controls a family's admin has over who belongs. It implements the HLD's tenancy model: a **family** is the tenant, a family has one or more **babies**, and **caregivers** each have their own sign-in and belong to one family. Every caregiver in a family has access to all of its babies.

The design follows the HLD tenet *Fast entry over complete entry*: starting a family asks only for the first baby's name, and every other detail is added later. It is also deliberately small in its controls: one admin per family, who manages the join code and can remove caregivers, and no other permission distinctions.

Sign-up, sign-in, the API conventions and storage conventions come from the stack (`STACK-INFRA-030`–`035`, `STACK-WEB-010`–`012`, `STACK-API-*`). The storage keys for families, caregivers and babies, and the per-baby authorization check made on every request, belong to the Platform design.

## Getting Started

Anyone can create an account through the Cognito hosted UI. After signing in, a caregiver who does not yet belong to a family sees a **Get started** screen with two choices:

- **Start a family** — enter the first baby's name. This creates the family, makes the caregiver its admin, and adds the baby, in one step.
- **Join a family** — enter a join code given by the family's admin. This adds the caregiver to that family.

A caregiver who belongs to a family never sees the Get started screen; a caregiver who is removed from their family sees it again on their next visit.

```
┌───────────────────────────────┐
│ Get started                   │
├───────────────────────────────┤
│ Start a family                │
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
| Admin | The caregiver who started the family; exactly one per family | Everything a caregiver can, plus manage the join code and remove caregivers |
| Caregiver | Everyone who joined with a code | Add babies, edit babies' profiles, see the family's babies and caregivers, and log and view entries for every baby |

The admin cannot be removed, and there is no way to promote another caregiver to admin.

## Join Code

The join code is how a new caregiver gets into a family, and works the way the admin would share a short code by text or out loud:

- Only the admin can generate, view and revoke it. A family has at most one join code at a time; generating a new one replaces the old one.
- A code is 8 characters, letters and digits, generated with a cryptographically secure random source.
- A code expires 48 hours after it is generated.
- A code is single-use: when a caregiver joins with it, the code is deleted in the same transaction that adds them, so two people entering the same code at once cannot both join. The admin generates a new code for each new caregiver.
- Codes are stored in the stack's ephemeral table (`STACK-API-036`–`038`).

A caregiver who already belongs to a family cannot join another one.

## Babies

A baby's profile is a **name**, required, and a **date of birth**, optional and added whenever the caregiver knows it. Adding a baby asks only for the name. Any caregiver in the family can add a baby or edit a baby's name and date of birth, and every caregiver in the family has access to a new baby as soon as it is added.

- Name: 1–40 characters after trimming surrounding whitespace.
- Date of birth: a calendar date (`YYYY-MM-DD`), not in the future, and removable once set.

## Family Screen

Every caregiver can open the family screen, which lists the family's babies and caregivers. From it, any caregiver can add a baby and edit a baby's profile. The admin additionally sees the join code section — the current code and when it expires, with actions to generate a new code or revoke the current one — and a remove action next to each caregiver other than themselves. Caregivers are identified by their email address.

## API

Caregivers are identified by their email address from the Cognito ID token (`STACK-API-024`, `STACK-API-034`). All errors use the stack's error body (`STACK-API-025`).

| Endpoint | Method | Who | Request | Success | Errors |
|---|---|---|---|---|---|
| `/family` | GET | Any signed-in user | — | 200: the caller's family — their role, the babies, the caregivers | 404 if the caller has no family |
| `/family` | POST | A user with no family | `{ "babyName" }` | 201: the new family | 400 invalid name; 409 caller already has a family |
| `/family/join` | POST | A user with no family | `{ "code" }` | 200: the joined family | 400 malformed code; 404 code not found or expired; 409 caller already has a family |
| `/family/code` | GET | Admin | — | 200: `{ "code", "expiresAt" }` | 403 not admin; 404 no current code |
| `/family/code` | POST | Admin | — | 201: `{ "code", "expiresAt" }`, replacing any existing code | 403 not admin |
| `/family/code` | DELETE | Admin | — | 204 | 403 not admin |
| `/family/caregivers/{email}` | DELETE | Admin | — | 204 | 403 not admin; 404 not a caregiver in the family; 409 target is the admin |
| `/babies` | POST | Any caregiver | `{ "name" }` | 201: the new baby | 400 invalid name; 404 caller has no family |
| `/babies/{babyId}` | PATCH | Any caregiver with access to the baby | `{ "name"?, "dateOfBirth"? }` (`dateOfBirth: null` clears it) | 200: the updated baby | 400 invalid field; 404 baby not found or not accessible |

Every endpoint requires the Cognito authorizer. The family returned by `GET /family` lists only the caller's own family; a baby outside the caller's family is reported as not found, never as forbidden, so its existence is not revealed.

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| How a caregiver joins | Signs up, then enters a join code from the admin | Invite link sent through a messaging app; email invite sent by the app through SES | A short code can be texted or read aloud, needs no email infrastructure, and reuses the stack's ephemeral-code pattern. A link offers one fewer step but carries the same secret in a form that is easy to forward; email needs SES, domain verification, and lands in spam. |
| Join code lifetime and use | 48-hour expiry, single-use, one current code per family, replaced on regeneration | Long-lived reusable family code | Anyone holding a reusable code could join at any time; single-use with a short expiry limits a leaked code to one join within two days. The cost is generating a code per caregiver, which is rare. |
| Roles | One admin (the creator) with join-code and removal control; everyone else equal | Several admins with promotion; all caregivers equal | Removing people and controlling entry are the only controls a family needs now. All-equal would let any caregiver remove a parent; multiple admins add promotion, demotion and last-admin rules for no current need. |
| Who manages babies | Any caregiver adds babies and edits profiles | Admin only | Adding and correcting a baby's details is routine, non-destructive work that whoever is holding the baby should be able to do. Deleting a baby, which is destructive, is not offered. |
| Families per caregiver | One | Several, with a family switcher | One family covers parents and most helpers; storing membership so several can be allowed later keeps the extension open without building a switcher now. |
| Baby profile at setup | Name only; date of birth optional, added later | Name and date of birth required; also birth weight, sex and photo | Parents may set up the app before the birth or not have every detail at hand. Asking only for a name gets them logging immediately, per *Fast entry over complete entry*. |
| Where the family is created | An explicit API call from the Get started screen | Cognito post-confirmation trigger creating a family for every new account | A new account may be joining an existing family; creating a family at sign-up would leave joiners with an empty family to discard. |
| Caregiver identifier | Email address from the ID token | Cognito `sub` | Matches the stack's user-identifier convention (`STACK-API-034`). Email changes are not supported; see Deferred. |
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
- `docs/intent/stack/` — sign-up and sign-in (`STACK-INFRA`, `STACK-WEB`), API and storage conventions (`STACK-API`)
- Platform design (not yet written) — storage keys and the per-baby authorization check
