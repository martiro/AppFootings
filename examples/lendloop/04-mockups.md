# LendLoop: Mock-ups

| Version | Date | Status | Purpose |
|---|---|---|---|
| 1.0 | 2026-11-25 | validated | Screens of the app, linked to features and rules |

Form factor: mobile first (phones, portrait). Style: [Visual guidelines](03-visual-guidelines.md). The screens are linked into a clickable [navigable prototype](prototype/index.html) (see [Processes](05-processes.md)).

## Navigation map

Decided before drawing the screens, from the usage columns of the [Master feature list](02-master.md#4-feature-list).

### Primary navigation
- **Phone app (members):** a bottom tab bar with five items, the most a phone bar holds: **Nearby** (S-02, start screen) · **My loans** (S-06) · **Add** (S-03, the create action) · **Chat** (S-09) · **Profile** (S-11). Everything about a single group lives inside the group, reached from the group selector, not in the bar.
- **Admin console (platform admins):** a separate desktop web app with a sidebar. S-12 is its home; Service status (S-13) is a sidebar item.

### Feature placement
| Feature | Placement | Path |
|---|---|---|
| F-01 Account and profile | primary (Profile) | S-01 at sign-in, then Profile → S-11 |
| F-02 Neighbourhood groups | secondary, in the group selector menu | S-02 › group selector → S-10 |
| F-03 Borrow an item | primary (Nearby) | S-02 → S-04 → S-05 |
| F-04 Lend an item | primary (Add) | Add → S-03 |
| F-05 Loan lifecycle | primary (My loans) | S-06 → S-08 |
| F-06 Chat | primary (Chat); contextual on S-04 ("Ask … a question") and S-08 | Chat → S-09 |
| F-07 Notifications | settings: push opt-outs in Profile; in-app as tab badges | S-11 |
| F-08 Group rules | secondary, inside the group | S-02 › group selector → Group settings → S-10 |
| F-09 Reliability record | contextual: on each request in S-07; on the profile | S-07, S-11 |
| F-10 Platform admin console | admin area (desktop web app) | S-12, S-13 |

### Reachability of frequent tasks
| Task | Frequency | Path | Taps from the start screen |
|---|---|---|---|
| Find and request an item (F-03) | weekly | Nearby → item → Request to borrow | 2 to the request form, 3 to send |
| Answer a request (owner, F-03) | weekly | N-03 → S-07 · in the app: My loans › Lending → request | 1 from the notification · 2 in the app |
| Check my loans (F-05) | weekly | My loans | 1 |
| Reply in a chat (F-06) | daily during a loan | Chat → conversation | 2 |
| Add an item (F-04) | occasional | Add | 1 |
| Change group rules (F-08) | rare | group selector → Group settings | 2 (accepted: rare task, group admins only) |

### Role differences
- **Member (ROLE-MB):** the tab bar above. In Group settings (S-10) the rules are read-only.
- **Group admin (ROLE-GA):** the same tab bar. In S-10 of the groups they administer, the rules become editable and three more entries appear: *Members* (make admin, remove, P-08), *Invitations to confirm* and *Reported content*. They are hidden for members, who can never use them.
- **Disabled, not hidden:** "Request to borrow" on S-04 stays visible but disabled, with the reason, when the member has an overdue loan (R-09), because the member can do it again later.
- **Platform admin (ROLE-PA):** works in the admin console only.

### Entry points from outside
| Entry point | Opens | Logged out or not allowed |
|---|---|---|
| N-03 New request | S-07, on that request | S-01, then S-07 |
| N-04 Request accepted | S-09, the loan conversation | S-01, then S-09 |
| N-05 Request declined / expired / cancelled | S-06, on that request | S-01, then S-06 |
| N-06 / N-07 Return reminder, loan overdue | S-08, that loan | S-01, then S-08 |
| Shared item link | S-04 | S-01, then S-04. Not a member of any group where the item is visible: a message, then S-02 |
| Group invitation link | the join request (P-01) | S-01 (sign-up or sign-in), then the join request |
| Probe alert email (platform admin) | S-13 | admin sign-in, then S-13 |

### Global elements
- **Search:** at the top of S-02, within the current group filter (VIS-01).
- **Create:** the Add tab.
- **Notifications:** tab badges on My loans and Chat, counted across all groups. No notifications centre in the first release (future evolution in the Master).
- **Profile:** the Profile tab.

### Context switcher
The **group selector** at the top of S-02 is the context switcher and always shows the current group. Its menu lists the member's groups (last used first), **All my groups** (VIS-01), **Group settings** for the current group (S-10), and **Join or create a group**. With a single group, "All my groups" is hidden. Rules: [Master › Multi-context visibility](02-master.md#6-multi-context-visibility).

### Navigation diagram
```mermaid
flowchart TD
    S01[S-01 Sign in] --> S02
    subgraph Tabs[Bottom tab bar]
        S02[S-02 Nearby items]
        S06[S-06 My loans]
        S03[S-03 Add item]
        S09[S-09 Chat]
        S11[S-11 Profile]
    end
    S02 --> S04[S-04 Item detail] --> S05[S-05 Borrow request]
    S02 -. group selector .-> S10[S-10 Group settings]
    S04 -. ask a question .-> S09
    S06 --> S07[S-07 Owner requests]
    S06 --> S08[S-08 Loan detail]
    S08 -. chat .-> S09
    N03([N-03 · push]) -.-> S07
    LINK([Shared item link]) -.-> S04
    subgraph Web[Admin console · desktop web]
        S12[S-12 Admin console] --> S13[S-13 Service status]
    end
```

---

## Screen index
| ID | Screen | Area | Features |
|---|---|---|---|
| S-01 | Sign in | Account | F-01 |
| S-02 | Nearby items | Borrowing | F-03 |
| S-03 | Add item | Lending | F-04 |
| S-04 | **Item detail** | Borrowing | F-03, F-04 |
| S-05 | Borrow request | Borrowing | F-03 |
| S-06 | My loans | Loans | F-05 |
| S-07 | Owner requests | Lending | F-03, F-09 |
| S-08 | Loan confirmed / loan detail | Loans | F-03, F-05 |
| S-09 | Chat | Chat | F-06 |
| S-10 | Group settings | Groups | F-02, F-08 |
| S-11 | Profile | Account | F-01, F-07, F-09 |
| S-12 | Admin console (desktop web) | Platform | F-10 |
| S-13 | Service status (desktop web) | Platform | F-10 |

---

## S-02 · Nearby items

![S-02 Nearby items and S-06 My loans](../../docs/images/example-screens.png)

### What it covers
- **F-03** Borrow an item: entry point
- **PAR-01** Search radius · default 2 km · set by the member
- **R-06** The status chip shows when an item is on loan ("On loan until Sat")
- **VIS-01** Nearby items unified across groups, with the group selector as filter
- **P-03** Process "Borrow an item", step 1

### How it works
1. Start screen of the app (Nearby tab). It shows the items of the current group, nearest first, within the search radius.
2. The group selector is the context switcher: it shows the current group and switches between the member's groups. "All my groups" shows the items of every group, each with its group label (VIS-01). The same menu opens Group settings (S-10).
3. Search and category chips filter the list. "Within 2 km" opens the radius setting.
4. Tapping an item opens S-04.
5. Empty state: no items in the group yet → invitation to add the first one (S-03).

---

## S-04 · Item detail

![S-04 Item detail](../../docs/images/example-mockup.png)

### What it covers
- **F-03** Borrow an item: entry point of the request
- **R-05** A loan lasts at most the group's maximum (shown as a chip)
- **R-06** Days already on loan cannot be selected
- **R-09** Requests blocked while the member has an overdue loan
- **PAR-02** Max loan duration · default 3 days · set by the group admin
- **PAR-03** Owner answer time · default 48 h · platform parameter
- **P-03** Process "Borrow an item", step 1

### How it works
1. Opened from the nearby list (S-02) or from a shared link.
2. The availability strip shows the next 7 days: green means free, red means already on loan. Tapping a free day pre-fills the request dates.
3. "Request to borrow" opens S-05. If the item is unavailable for the whole week, or the member has an overdue loan (R-09), the button is disabled and the reason is shown.
4. "Ask Giulia a question" opens a chat invitation (F-06). The owner must accept it before messages arrive.
5. Empty state: no photo → category icon. Error state: item withdrawn → banner, then back to the list.

---

---

## S-06 · My loans

Shown next to S-02 in the image above.

### What it covers
- **F-05** Loan lifecycle
- **E-03 / E-04** Request and loan states, shown as chips
- **N-06** Return reminder, also shown inline ("Return by Sat 15 · tomorrow")
- **VIS-02** One personal list across all groups
- **P-03** Outcome of variant 3a (a declined request appears here)

### How it works
1. My loans tab, or a notification (N-05). It lists requests and loans of all the member's groups together (VIS-02); the group is shown in the detail (S-08). Two tabs: *Borrowing* (what I asked for) and *Lending* (my items lent to others).
2. **Requests** shows pending, approved, declined and expired requests. Pending ones show the remaining answer time (PAR-03).
3. **Loans** shows active and past loans. A loan due within PAR-04 shows the warning chip; an overdue one turns red.
4. Tapping a row opens the loan or request detail (S-08). On the *Lending* tab, a pending request opens S-07, where the owner answers it.
5. Empty state: nothing borrowed yet → shortcut to S-02.

---

## Other screens
S-05, S-07 and S-08 appear in the screen sequence of [P-03](05-processes.md#p-03--borrow-an-item). The remaining screens follow the same section structure. They are omitted in this example, and so is the S-02 variant for a member with a single group (no "All my groups" in the selector).
