# High-Level Design: baby-tab

## Problem

A newborn eats 8–12 times a day, goes through 6 or more diapers, and sleeps 14–17 hours in short stretches around the clock. Parents are asked to keep track of all of it — the pediatrician asks "how often is the baby eating?" and "how many wet diapers today?", the next caregiver on shift needs to know when the baby last ate and from which side, and wet-diaper counts are the main early sign that the baby is getting enough to eat.

The people doing this tracking are sleep-deprived, often holding the baby with one hand, frequently in the dark. Paper logs get lost and can't be shared between caregivers; general-purpose notes apps make every entry a typing task. When logging is slow, parents stop logging, and the record is least complete exactly when it matters most.

## Approach

### One-tap logging

The home screen is a set of large buttons, one per common event. A single tap records the event at the current time with sensible defaults; anything more specific (an amount, a stool color, a correction to the time) is optional detail added afterward by editing the entry. Events with a duration — a breastfeed, a sleep — are started and stopped with a tap, with a running timer shown in between.

### At-a-glance status

The same screen answers the questions caregivers ask most: how long since the last feed and which side it ended on, how long since the last diaper, whether the baby is asleep and for how long. Daily totals (feeds, wet and dirty diapers, total sleep) are one step away, in a form that can be shown to a pediatrician.

### Families, babies, and caregivers

The app is organized around three things, and these terms are used throughout the design:

- **Family** — the tenant. Every piece of data belongs to exactly one family, and no data is ever visible across families.
- **Baby** — a child within a family. A family can have several babies (twins, siblings). Every logged event belongs to one baby.
- **Caregiver** — a person with their own sign-in who belongs to a family: a parent, grandparent, nanny, night nurse.

Access is decided per baby. In this version every caregiver can see and log for every baby in their family. Limiting a caregiver to specific babies — for example, a nanny who looks after only the younger sibling — is a planned addition; because access is already decided per baby, adding it needs no change to how data is stored or checked. Every caregiver with access to a baby sees the same log for that baby, so an entry made on one caregiver's phone appears for the others and handoffs between shifts need no verbal recap.

## Target Users

- **Parents and caregivers of a newborn (0–3 months)** — primary. Using a phone browser, often one-handed, often at night, often exhausted. They need logging to take seconds and the current status to be readable at a glance.
- **Secondary caregivers** (a grandparent, a nanny, a night nurse) — log during their shifts and read the status at handoff. Same posture, less familiarity with the app.

The pediatrician is a consumer of the daily summaries, shown to them by a parent, not a user of the app.

## Goals

- Recording a common event (wet diaper, dirty diaper, start or stop a feed, start or stop a sleep) takes one tap from the home screen once the app is open.
- The home screen shows, without scrolling, the time since the last feed (and the side it ended on, for breastfeeds), the time since the last diaper, and the current sleep state.
- An entry made by one caregiver is visible to every other caregiver with access to the same baby.
- A family with several babies can track each one separately, and switching between babies on the home screen takes one tap.
- The app is comfortable to use in a dark room: a dim interface and large touch targets.
- A caregiver can produce a daily summary of feeds, diapers, and sleep to show a pediatrician.

## Non-Goals

- **Not a medical device.** The app records and displays what caregivers log; it does not diagnose or replace a pediatrician's guidance.
- **No tracking beyond feeding, diapers, and sleep** in this version — growth, temperature, medications, appointments, vaccines, and milestones are out of scope until these three areas are solid.
- **No pumping tracking** in this version. Feeding covers what the baby eats (breastfeeds and bottles); pumping is about the parent's milk supply, is irrelevant to formula-feeding families, and can be added later as its own event type.
- **No limiting caregivers to specific babies** in this version; every caregiver in a family has access to all of its babies.
- **No native mobile apps.** The app is a web app used in a phone's browser.
- **No offline use.** The app requires an internet connection; entries are saved directly to the server, not queued on the phone.
- **No social or public sharing.** The log is visible only to the baby's caregivers.

## Tenets

- **Fast entry over complete entry.** When an entry could ask for more detail, record it in one tap with defaults and let the caregiver add detail afterward, rather than asking up front.

## System Design

```mermaid
flowchart LR
  subgraph Phone["Caregiver's phone browser"]
    SPA["Angular app<br/>(hosted on Netlify)"]
  end
  Cognito["Amazon Cognito<br/>user pool + hosted UI"]
  APIGW["API Gateway<br/>(Cognito authorizer)"]
  Lambda["Go Lambda functions<br/>(ARM64)"]
  DDB[("DynamoDB")]

  SPA -- "sign in (OAuth code + PKCE)" --> Cognito
  SPA -- "HTTPS + ID token" --> APIGW
  APIGW --> Lambda
  Lambda --> DDB
```

- **Frontend** — a zoneless, signal-based Angular single-page app styled with Tailwind, deployed to Netlify. It holds the home screen, timers, history, and summaries, and calls the API for all reads and writes.
- **Authentication** — Amazon Cognito user pool with the hosted UI. The app attaches the caregiver's Cognito ID token to every API call.
- **API** — API Gateway in front of Go Lambda functions. API Gateway rejects requests without a valid Cognito token; the Lambdas then check that the caller is a caregiver in the baby's family with access to that baby before any read or write.
- **Storage** — DynamoDB holds families, caregivers and their baby access, baby profiles, and the logged events. Every item of family data — the family, its caregivers' memberships, its babies and their events — is keyed under its family, so one family's data cannot be reached through another family's keys. Users' profiles, keyed by email, and short-lived join codes, keyed by code, are the only items outside a family. Nothing is hard-deleted: removing a caregiver, deleting an entry, or any other deletion marks the record inactive and keeps it. Short-lived records, such as join codes, are the exception: they expire or are consumed (`STACK-API-036`–`038`).
- **Infrastructure** — all AWS resources are defined in one AWS CDK (TypeScript) stack, deployed to `us-east-1`.

How the system is built — repository layout, build and CI, API and infrastructure conventions, frontend conventions — is the **stack**, a product-independent design in `docs/intent/stack/`. Product designs cite its specs (`STACK-*`) and never restate them.

### Design components

Each product component below is a low-level design under `docs/intent/`, owning its own requirements:

| Component | Covers |
|---|---|
| Family & access | Signing up, starting a family or joining one with a join code, adding babies and their profiles, the family admin's controls |
| Home screen | The one-tap buttons, running timers, and at-a-glance status |
| Feeding | Breastfeeds (side, start, end), bottle feeds (amount, breast milk or formula) |
| Diapers | Wet, dirty, or both; optional stool color and consistency |
| Sleep | Sleep start and end, current sleep state |
| History & summaries | The timeline of entries, editing and deleting entries, daily totals |
| Platform | The data model for families, babies, caregivers and events, its DynamoDB keys, and how per-baby authorization is enforced |

The stack is a separate subtree, `docs/intent/stack/` (prefix `STACK`), with its own components: Workflow, API, Infra and Web.

## Key Design Decisions

- **Shared, server-backed log rather than on-device storage.** Handoffs between caregivers are a primary reason to track at all, and an on-device log cannot show one caregiver's entries to another. The cost is accounts, a backend, and hosting; an on-device-only app would be simpler and free to run but would leave each phone with its own partial log. A self-hosted home server was also considered and rejected: it shares the log but is unreachable away from home and leaves the family maintaining hardware.
- **The family is the tenant; access is granted per baby.** Siblings share caregivers, so inviting a caregiver once to a family is simpler than sharing each baby separately; per-baby access still lets a family limit a caregiver who looks after only one child. Two alternatives were considered. Sharing each baby individually, with no family, makes siblings a repeated chore and leaves no natural owner for shared settings. Family-wide access with no per-baby limit is simpler to authorize but cannot express "this caregiver looks after only one of our children". Because every authorization check is made against a specific baby, family-wide access is simply the case where a caregiver has access to every baby.
- **AWS serverless stack: Cognito, API Gateway, Go Lambdas, DynamoDB, CDK; Angular frontend on Netlify.** This is the team's established stack, with existing conventions for each piece; those conventions are the stack design, kept free of anything specific to this product so the same design serves other projects. Serverless keeps the running cost near zero for a single family's traffic, which is a few hundred requests a day.
- **Soft deletion only.** A removed caregiver's entries must still show who logged them, and a mistaken deletion must be recoverable, so deleted records are marked inactive rather than removed. Hard deletion would keep tables smaller but would orphan entries from their authors and make every delete permanent. Sign-in is controlled by Cognito and is unaffected: a removed caregiver can still sign in, but belongs to no family.
- **Edit after, not ask before.** Following the *Fast entry over complete entry* tenet, every event can be recorded with defaults and corrected later, so the edit path is a first-class feature (History & summaries), not an afterthought.

## Success Metrics

- Caregivers keep logging through the night: the log for a typical day shows roughly 8–12 feeds and 6 or more diapers, not a daytime-only record. A log that thins out overnight signals that entry is too slow.
- A second caregiver can take over a shift using only the home screen, without asking the previous caregiver anything.
- A parent can answer the pediatrician's standard questions (feeds per day, wet and dirty diapers per day, sleep) from the daily summary.

## Open Questions

- **Prefilled guesses vs. always asking.** Should the app prefill its best guess where one exists (the opposite breast from the last feed, the same bottle amount as last time), or never assume? Undecided; to be settled before the Feeding design.
- **Recording only vs. flagging concerns.** Should the app only display facts ("3h since last feed"), or also flag possible concerns ("fewer wet diapers than typical for day 4")? Undecided; flags would never be diagnoses either way.

## References

- [Linked-Intent Development](https://linked-intent.dev)
- Stack conventions: the `jeff-*` agents and skills in `.claude/agents/` and `.claude/skills/`, synced from [jbaranski/jeff-claude](https://github.com/jbaranski/jeff-claude) by `make sync-plugins`
