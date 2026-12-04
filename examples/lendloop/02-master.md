# LendLoop: Master (functional specification)

| Version | Date | Status | Purpose |
|---|---|---|---|
| 1.0 | 2026-11-25 | validated | Functional specification and source of truth |

> Source of truth. Every decision is written here first and then cascaded to the other documents.
> *Example excerpt: F-03 is complete; the other features are summarised.*

## 1. Purpose and scope
See [Brief](01-brief.md). The first release covers neighbourhood groups, item catalogue, borrowing, loan lifecycle, chat, notifications and the platform admin console.

## 2. Glossary
| Term | Meaning |
|---|---|
| Group | A neighbourhood community. Members only see items of their own groups |
| Item | Something a member makes available for lending |
| Request | A borrower's proposal to borrow an item for given dates |
| Loan | An accepted request, from pick-up to return |
| Owner / Borrower | Positions of a member in a loan. They are not separate roles |

## 3. Roles and permissions

### Roles
| ID | Role | Purpose | Who holds it | Several at once |
|---|---|---|---|---|
| ROLE-MB | Member | Lends and borrows inside their groups | every user, on joining a group | — |
| ROLE-GA | Group admin | A member who also manages invitations, members, group rules and reported content | the group's creator, then members named by a group admin | yes: also a member, and held per group (section 6) |
| ROLE-PA | Platform admin | Handles platform parameters and escalated reports | the platform team, assigned outside the app | no: platform admins have no member account with the same identity |

### Permission matrix
The only matrix of the project; Solution design § 2 states how it is enforced.

| Action | ROLE-MB | ROLE-GA | ROLE-PA |
|---|---|---|---|
| Send a request (F-03) | ✓ same group, no overdue loan | ✓ same conditions | — |
| Accept / decline a request | ✓ own items only | ✓ own items only | — |
| Cancel own pending request | ✓ | ✓ | — |
| Change PAR-02 | — | ✓ own groups | — |
| Change PAR-03 | — | — | ✓ |
| Remove an item from the group | own items | ✓ (R-12, logged) | ✓ |
| Read a reported chat message | — | — | ✓ (R-13, logged with reason) |
| View Service status, run a check | — | — | ✓ |
| Make a member group admin, or revoke it | — | ✓ own groups | — |
| Remove a member from the group | — | ✓ own groups (sensitive) | — |
| Leave a group | ✓ | ✓ unless the last group admin (R-15) | — |

### Ownership rules
- The **owner** of an item edits or withdraws it, answers requests (accept, decline, suggest dates) and confirms the return.
- The **borrower** cancels their own pending request (R-08) and confirms the pick-up.
- Nobody acts on behalf of another member. A group admin can remove someone else's item from the group (R-12) but cannot edit it or act on its loans.

### Role lifecycle
- Joining a group makes a user ROLE-MB in that group (R-03). Creating a group makes them its first ROLE-GA.
- A group admin can make another member group admin, or revoke it, in their own groups. Nobody can make themselves admin.
- Leaving a group or being removed: R-14 applies. Revoking ROLE-GA keeps the person a member; their past admin actions stay in the audit log.
- **R-15** Every group always has at least one group admin. The last one cannot leave, be removed or step down without first naming another admin (P-08).

### Sensitive actions
| Action | Safeguard | Audit |
|---|---|---|
| Remove a member from the group | confirmation with a reason, shown to the removed member | actor, member, reason, time |
| Remove someone else's item (R-12) | confirmation with a reason | actor, item, owner, reason, time |
| Read a reported chat message (R-13) | allowed only on reported messages; reason required | actor, message, reason, time |

### Data visibility per role
- Members see the approximate distance only; the exact address goes to the counterpart once a loan is accepted (section 7).
- The reliability record (F-09) is visible to group members as totals only (VIS-05).
- Group admins see reports about content in their groups; platform admins see a private message only when it is reported (R-13).

Roles are held per group (section 6). Platform admins are separate from the roles inside groups, and their access to private content is limited and logged (F-10).

## 4. Feature list
Usage columns feed the [navigation map](04-mockups.md#navigation-map). MB = member, GA = group admin, PA = platform admin.

| ID | Feature | Roles | Frequency | Situation | External entry | Screens | Processes |
|---|---|---|---|---|---|---|---|
| F-01 | Account and profile | MB, GA | occasional | standalone | — | S-01, S-11 | — |
| F-02 | Neighbourhood groups | MB, GA | rare | standalone | invitation link | S-10 | P-01, P-08 |
| F-03 | **Borrow an item** | MB, GA | weekly | standalone | shared item link; N-03 for the owner | S-02, S-04, S-05, S-07, S-08 | P-03 |
| F-04 | Lend an item (catalogue) | MB, GA | occasional | standalone | — | S-03, S-04 | P-02 |
| F-05 | Loan lifecycle | MB, GA | weekly; daily during a loan | follows F-03 | N-05, N-06, N-07 | S-06, S-08 | P-04, P-05 |
| F-06 | Chat | MB, GA | daily during a loan | step inside F-03 and F-05, or standalone | N-04 | S-09 | P-03 (step 4) |
| F-07 | Notifications | MB, GA | — | inside every flow | — | S-11 (opt-outs) | all |
| F-08 | Group rules | GA edits, MB reads | rare | standalone | — | S-10 | P-06 |
| F-09 | Reliability record | MB, GA | occasional | step inside F-03 (owner checks the borrower) | — | S-07, S-11 | P-04 |
| F-10 | Platform admin console | PA | daily | standalone | probe alert email | S-12, S-13 | P-07 |

## 5. Features

### F-01 Account and profile (summary)
Sign-up by email or phone, name, photo, approximate address used only to compute distances. Account deletion blocked while the user has an active loan (R-02).

### F-02 Neighbourhood groups (summary)
A member can belong to several groups; what they see across groups is decided in section 6 (VIS-01 to VIS-05, R-14). Joining is by invitation from any member, confirmed by a group admin (R-03).

### F-03 Borrow an item

**Description.** A member finds an available item in their groups, chooses the dates and sends a request to the owner. The owner accepts, declines or suggests other dates. When a request is accepted, a loan is created and a private chat between the two opens with the confirmation.

**Rules**
- **R-05** A loan lasts at most the group's maximum duration (PAR-02, default 3 days). If the item's owner belongs to several shared groups, the highest maximum applies.
- **R-06** Days on which the item is already on loan or reserved cannot be selected.
- **R-07** The owner has PAR-03 (default 48 h) to answer. After that the request expires automatically, with no penalty for anyone.
- **R-08** A borrower can have at most one pending request per item. They can cancel it until the owner answers.
- **R-09** A member with an overdue loan cannot send new requests until the item is returned. The reason is shown on the button.

**Edge cases**
- The owner withdraws the item while a request is pending → the request is cancelled and the borrower is notified (N-05).
- Two requests for overlapping dates → both stay pending; accepting one automatically declines the other with the message "dates no longer available".
- The owner suggests other dates → the borrower accepts, which creates the loan, or cancels.

**Defaults:** PAR-02 = 3 days, PAR-03 = 48 h.

**Links:** S-02, S-04, S-05, S-07, S-08 · P-03 · E-03, E-04 · N-03, N-04, N-05

### F-04 to F-10 (summary)
- **F-04** Items have photo (optional, category icon if missing), category, description and lending notes.
- **F-05** Loan states and reminders: see E-04. The owner confirms the return.
- **F-06** Private chat between two members. Writing to a member you have no loan with requires an accepted chat invitation.
- **F-07** Notifications: see N-01 to N-07.
- **F-08** Group rules: maximum loan duration, who can invite. Every rule has a default.
- **F-09** Reliability record: number of loans returned on time, visible to group members. No star ratings.
- **F-10** Platform admin console, for platform admins (ROLE-PA), in the first release. It covers platform parameters, an immutable audit log of admin actions, escalated reports, product metrics, communications to members and a **Service status** page (current status, check history, "run check now"). **R-13** Admins see private content (a chat message) only when it has been reported, and every access is logged with the reason.

## 6. Multi-context visibility
Trigger: a member can belong to several neighbourhood groups that work the same way (F-02).

### Visibility matrix
| ID | Information | Strategy | Default | Reason |
|---|---|---|---|---|
| VIS-01 | Nearby items (S-02) | Unified with filter | Filter = current group. "All my groups" shows every item with its group label | Members borrow from any of their groups (R-05 covers items shared in several groups); one group at a time keeps the list short |
| VIS-02 | My loans and requests (S-06) | Aggregated | One personal list across all groups; the group is shown in the loan detail (S-08) | Personal overview: the counterpart's name already identifies the loan |
| VIS-03 | Group rules and settings (S-10) | Segregated | Current group only | Shared work of one group |
| VIS-04 | Chat conversations (S-09) | Unified with filter | Filter = all groups; each conversation shows the group of its loan or item | Conversations are personal, but the label says which neighbourhood they belong to |
| VIS-05 | Reliability record (S-07, S-11) | Aggregated | Totals across groups only | Same unit everywhere (loans returned on time). It never shows in which groups the loans happened, so one group learns nothing about another |

### Decisions
- **Current group.** The one selected in the group selector on S-02, always shown there. At start: the last used group; on first launch, the first group joined.
- **Context switcher.** The group selector on S-02 (see the [navigation map](04-mockups.md#navigation-map)). Switching changes the S-02 list and the group that "Group settings" opens. My loans, Chat and Profile do not change.
- **Actions with context.** Add item (S-03): "Visible in" preselects the current group; the owner can tick other groups before saving. A request belongs to the groups that borrower and owner share; R-05 applies.
- **Roles per group.** ROLE-GA is held per group: the same person can be admin of one group and a plain member of another. Rules, invitations and item removal are checked in the group concerned.
- **Notifications.** Every group notifies; each notification names the group of its item or loan. Muting a single group is a future evolution.
- **Settings.** The search radius (PAR-01) is per member; the maximum loan duration (PAR-02) is per group.
- **Search.** Within the current filter of S-02 (VIS-01).
- **Badges.** The My loans and Chat tab badges count across all groups.
- **Privacy across groups.** "All my groups" shows only items from groups the member belongs to and in which the owner made the item visible.
- **Edge cases.** One group: the selector shows the group name, and "All my groups" is hidden. Many groups: the selector lists the last used first, then alphabetical. An empty group: the S-02 empty state. Leaving or being removed from a group: **R-14** pending requests that exist only through that group are cancelled (N-05); active loans continue until returned; the member's items stop being visible in that group; past loans stay in the history.

## 7. Cross-cutting rules
- **History:** nothing is deleted. Requests and loans are cancelled and stay in the history, with who did what and when.
- **Privacy:** only the approximate distance is shown, never the address, until a loan is accepted.

## 8. Future evolutions
- Loan extension (placeholder).
- Waiting list for busy items (placeholder).
- Mute notifications for a single group (placeholder).
- Notifications centre (placeholder): in the first release, in-app notifications appear as tab badges and in the related lists.

## 9. Open points
| ID | Question | Status |
|---|---|---|
| OP-03 | Can a group admin remove an item? | Resolved → F-08, R-12 |
| OP-05 | What happens to requests from members with overdue loans? | Resolved → R-09 |
| OP-08 | Should borrowers see the owner's reliability record before requesting? | Open, not blocking |
| OP-11 | Pick-up reminders: one or two? | Open, not blocking |

## Appendix: traceability (row for F-03)
| Feature | Rules | Screens | Processes | Parameters | Phase | Tests | Prompt |
|---|---|---|---|---|---|---|---|
| F-03 | R-05 to R-09 | S-02, S-04, S-05, S-07, S-08 | P-03 | PAR-02, PAR-03 | 1 | T-030 to T-039, T-053 | PR-05 |
