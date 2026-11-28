---
parent: high-level-design
prefix: FAM
---

# Family & access

## Context and Design Philosophy

Family & access covers how caregivers sign in, how a family is created, how babies are added to it, and how additional caregivers join it. It implements the HLD's tenancy model: a **family** is the tenant, a family has one or more **babies**, and **caregivers** each have their own Cognito sign-in and belong to a family. Every caregiver in a family has access to all of its babies; limiting a caregiver to specific babies is a planned addition that the per-baby access model already accommodates.

The design follows the HLD tenet *Fast entry over complete entry*: setup should ask for as little as possible before a caregiver can start logging.

*This design is in progress. Its body is drafted once the open questions below are settled.*

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|

## Open Questions & Future Decisions

### Open — to settle before drafting this design

1. **How a caregiver joins a family.**
   - A. Invite link *(recommended)*: an admin creates a single-use link that expires after a few days and sends it through any messaging app; the recipient signs in or signs up and joins. No email infrastructure; the link must expire quickly because anyone holding it can join.
   - B. Email invite sent by the app through SES: only the named address can accept; requires SES setup and domain verification, and invites can land in spam.
   - C. Join code (e.g. `K7P-4QX`) typed by the new caregiver: easy to read aloud; requires typing and protection against guessing.
2. **Roles.**
   - A. Two roles, Admin and Caregiver *(recommended)*: admins invite and remove caregivers, add, edit and remove babies, and promote other admins; caregivers log and view only. The family's creator starts as an admin.
   - B. All caregivers equal: simpler, but any caregiver could remove a parent or delete a baby.
3. **Membership in more than one family** (a grandparent helping two families, a nanny working for two).
   - A. One family per caregiver for now *(recommended)*, with a model that can allow more later.
   - B. Several families from the start, with a family switcher.
4. **Baby profile at setup.**
   - A. Name and date of birth only *(recommended)*: date of birth lets the app show age ("day 4", "3 weeks").
   - B. Also birth weight, sex, and photo.
5. **Who can sign up.**
   - A. Open sign-up through the Cognito hosted UI *(recommended)*; a new account with no invite creates a family. Optionally offer "Sign in with Google".
   - B. Invite-only; the first accounts are created by an operator.

### Deferred

1. Removing a caregiver, leaving a family, and deleting a baby — defaults to be proposed when this design is drafted.
2. Limiting a caregiver to specific babies (planned addition per the HLD).

## References

- `docs/high-level-design.md` — *Families, babies, and caregivers*; Key Design Decisions
