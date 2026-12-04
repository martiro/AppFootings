# LendLoop: Solution design

| Version | Date | Status | Purpose |
|---|---|---|---|
| 1.0 | 2026-11-25 | validated | How the solution is structured |

> *Example excerpt: the aspects most related to F-03 are complete; the others are summarised.*

## 1. Domain model and states

| ID | Entity | Key relations |
|---|---|---|
| E-01 | Member | belongs to many Groups |
| E-02 | Group | has Members, Rules (PAR-02) |
| E-03 | Request | Item, Borrower, dates |
| E-04 | Loan | created from an accepted Request |
| E-05 | Item | Owner, Groups where visible |
| E-06 | Chat / Message | two Members, optional Loan |

```mermaid
stateDiagram-v2
    direction LR
    state "E-03 Request" as R {
        [*] --> Pending
        Pending --> Approved: owner accepts
        Pending --> Declined: owner declines
        Pending --> Expired: PAR-03 elapsed
        Pending --> Cancelled: borrower cancels / item withdrawn
        Pending --> Proposed: owner suggests dates
        Proposed --> Approved: borrower accepts
        Proposed --> Cancelled: borrower cancels
    }
    state "E-04 Loan" as L {
        [*] --> LoanApproved
        LoanApproved --> PickedUp: borrower confirms pick-up
        PickedUp --> Returned: owner confirms return
        PickedUp --> Overdue: end date passed
        Overdue --> Returned: owner confirms return
        LoanApproved --> LoanCancelled: either party, before pick-up
    }
```

Check against the Master: R-07 → *Expired*; R-08 → *Cancelled* from *Pending*; R-09 is based on any Loan in *Overdue*.

## 2. Roles and permissions: enforcement
Roles, the permission matrix, ownership rules and sensitive actions: [Master › Roles and permissions](02-master.md#3-roles-and-permissions). This section only says how they are enforced.
- **On the server, always.** Every API call checks the matrix; the app only hides or disables actions (navigation map, role differences).
- **Least privilege.** A new user is ROLE-MB in the groups they join and nothing more; the admin console uses separate accounts.
- **Per group and per object.** ROLE-GA is checked in the group concerned (Master, section 6), never against a role held in another group. Ownership is checked on the item or loan record (owner and borrower IDs).
- **Audit.** Role changes, member removals and the sensitive actions of the Master are written to the audit log (section 8).
- **Integrations.** The scheduler (request expiry, R-07) runs as a service account allowed only to expire requests and send reminders.

## 3. Parametrisation
| ID | Parameter | Level | Default | Range | Changed by | Used in |
|---|---|---|---|---|---|---|
| PAR-01 | Search radius | user | 2 km | 0.5–10 km | Member | S-02 |
| PAR-02 | Max loan duration | user (group) | 3 days | 1–14 days | Group admin | R-05, S-04, S-05 |
| PAR-03 | Owner answer time | platform | 48 h | 12–96 h | Platform admin | R-07, S-05, S-07 |
| PAR-04 | Return reminder | platform | 1 day before end | 0–3 days | Platform admin | N-06 |
| PAR-05 | Overdue reminder interval | platform | 24 h | 12–72 h | Platform admin | N-07 |
| PAR-06 | Max photos per item | platform | 5 | 1–10 | Platform admin | S-03 |
| PAR-08 | Health-check results retention | platform | 90 days (daily rollups kept 2 years) | 30–365 days | Platform admin | S-13 |
| FF-waitlist | Waiting list (future) | feature flag | off | on/off | Platform admin | — |

Group parameters are explained with one discreet line under each field in S-10. PAR-01 is set per member and applies in every group; PAR-02 is set per group (Master, section 6).

## 4–5. Modularity and integrations (summary)
Pluggable push provider (INT-01) and map/geocoding provider (INT-02), each behind its own interface. Cookieless analytics sits behind a single analytics component, so the provider can be replaced or switched off in one place.

## 6–7. Form factor and app type
Mobile first. Cross-platform app (iOS and Android) from a single code base. A web version for members is not in scope for the first release; the platform admin console (F-10) is a desktop web app.

## 8. Audit and traceability
Every state change of E-03 and E-04 is logged with actor, timestamp and before/after state. Group admins can see the history of their groups. Role changes and member removals are logged with actor, member, reason and time. Nothing is hard-deleted.

## 11. Notifications
| ID | Event | Recipients | Channel | Can disable |
|---|---|---|---|---|
| N-03 | New request | Owner | push + in-app | no |
| N-04 | Request accepted | Borrower and owner | posted in their private chat + push | no |
| N-05 | Request declined / expired / cancelled | Borrower | push + in-app | yes (push only) |
| N-06 | Return reminder | Borrower | push | yes |
| N-07 | Loan overdue | Borrower, then owner | push + in-app | no |

Every notification names the group of its item or loan (Master, section 6). Muting a single group is a future evolution.

## 13. Multi-tenancy (summary)
Groups are the contexts of the visibility matrix (Master, section 6). Every query is scoped to the groups the member belongs to, and items to the groups where the owner made them visible. The cross-group views (VIS-01 "All my groups", VIS-02, VIS-04) are built only from those groups; VIS-05 returns totals only, never per-group detail. When a member leaves a group, its data stops being visible to them at once (R-14).

## 14. Data lifecycle (summary)
Exact address never shown before a loan is accepted. On account deletion, the name is kept as "Former member" in the history of others' loans.

## 19. Measurable NFRs
| ID | Requirement |
|---|---|
| NFR-01 | S-02 list loads in < 1.5 s (p95) on 4G, also with "All my groups" (VIS-01) for a member of up to 10 groups |
| NFR-02 | Request notification delivered in < 30 s (p95) |
| NFR-03 | 99.5% monthly availability |
| NFR-04 | 20,000 members, peaks of 50 requests/min at the weekend |

## 20. Observability and product metrics
**Health check.** A dedicated endpoint, called by an external synthetic probe every 5 minutes, which alerts the platform admins when it fails.

| Component | Checked | Fails the main check |
|---|---|---|
| API and database (read and write) | yes | yes |
| Authentication | yes | yes |
| Object storage (item photos) | yes | yes |
| Scheduler (request expiry, R-07) | yes | yes |
| Push provider (INT-01), geocoding (INT-02) | yes, reported separately | no: reported as degraded |

It returns per-component status and timings, exposes no data, requires a key and is rate limited.

**Check history.** Every result is stored in a technical table (environment, timestamp, probe or manual, overall and per-component result, response time, error), kept for PAR-08 with daily rollups, and shown on S-13 Service status.

**Analytics.** Cookieless, behind one component (section 4–5). No cookie banner at launch, subject to LEG-08. Product metrics: groups activated, first loan within 7 days, loans per active member.

## 21. Platform admin console (F-10)
| Product trait | LendLoop | Console scope |
|---|---|---|
| always | yes | platform parameters (section 3), immutable audit log of admin actions |
| paid product | no | — |
| gradual rollouts or beta groups | no (FF-waitlist is a simple on/off) | — |
| several administrators | no, one platform admin team | — |
| from Standard up | yes | product metrics, communications to members, escalated reports with privacy limits (R-13), Service status (S-13) |
