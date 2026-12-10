# LendLoop: Project register (working rules)

Working tool maintained by AppFootings. Not a deliverable. It is an editable document, linked from the project's persistent instructions (the rules file from [PR-00](11-prompts/PR-00-context-and-rules.md)), so it is read first in every session.

## Project

| | |
|---|---|
| Project | LendLoop |
| Level | **Standard** |
| Reason | Several roles with hand-offs between people, personal and location data, user-generated content, no monetisation in the first release |
| Active triggers | personal data → full GDPR + data lifecycle · several roles and hand-offs → Roles and permissions section of the Master + Processes · user-generated content (item photos, descriptions) → DSA notice and action · behaviour to tune without releases → parameters · service for many users → platform admin console (F-10) in phase 1 · members in several groups → visibility matrix (VIS-01 to VIS-05), group selector as context switcher |
| Languages | Deliverables: English · App: English only in the first release · Code: English |

## Documents

| Lvl | Document | Status | Last change |
|---|---|---|---|
| 0 | [Brief](01-brief.md) | validated | Scenario 3 added (group admin) |
| 1 | [Master](02-master.md) | validated | Roles and permissions section with the permission matrix (moved from Solution design), R-15 |
| 2 | [Visual guidelines](03-visual-guidelines.md) | validated | Design tokens file and asset list added |
| 2 | [Mock-ups](04-mockups.md) | validated | Navigation map; S-02 and S-06 cite VIS- |
| 3 | [Processes](05-processes.md) | validated | P-08 Manage group members |
| 3 | [Navigable prototype](prototype/index.html) | validated | P-03 main path and variant 3a playable; tab bar and group selector clickable |
| 3 | [Solution design](06-solution-design.md) | validated | Section 2 now covers enforcement only |
| 4 | [Compliance](07-compliance.md) | draft | Waiting for legal review (LEG-07, LEG-08) |
| 4 | [Roadmap](08-roadmap.md) | validated | F-10 in phase 1 |
| 5 | [Architecture](09-architecture.md) | validated | Test and production, health check, plan limits |
| 6 | [Test plan](10-test-plan.md) | validated | T-056, T-057 permissions |
| 7 | [Implementation prompts](11-prompts/) | draft | PR-05 generated |

## Copies table

Content duplicated by hand. When the original changes, update every copy.

| Original | Copies |
|---|---|
| S-02 Nearby items | P-03 screen sequence (1), prototype (also with the group selector open) |
| S-04 Item detail | P-03 screen sequence (2), prototype |
| S-05 Borrow request | P-03 screen sequence (3), prototype |
| S-06 My loans | prototype (tab bar target, and variant 3a "Declined" state) |
| S-07 Owner requests | P-03 screen sequence (4), P-05 screen sequence (2), prototype |
| S-08 Loan confirmed | P-03 screen sequence (5), P-04 screen sequence (1), prototype |
| P-03 steps and variants | prototype (step panel) |
| Mock-ups › navigation map (tab bar, group selector) | prototype (tab bar and selector hotspots) |
| Master › feature list | Roadmap › phase tables |
| Solution design › parameters table | PR-05 (quoted values) |
| Visual guidelines › values | `design/tokens.json` (hand-off kit) |
| Mock-ups › screen drawings | `design/mockups/` (hand-off kit) |
| Master › permission matrix | PR-05 (quoted rows) |

## Working rules

**Update order.** Master → Visual guidelines, Mock-ups → Processes, prototype, Solution design → Compliance, Roadmap → Architecture → Test plan → Prompts. Every change goes through the change procedure.

**Screen copies.** In [Processes](05-processes.md), under each process, in the "Screen sequence" block: numbered copies in step order, each with the screen name and the steps covered, arrows labelled with the action, then a line of links to the originals. Every copy is listed in the copies table above.

**Counters to keep aligned**

| Counter | Value | Listed in |
|---|---|---|
| Features | 10 (F-01 to F-10) | Master › Feature list, Roadmap |
| Screens | 13 (S-01 to S-13) | Mock-ups › Screen index |
| Processes | 8 (P-01 to P-08) | Processes › Process index |
| Open points | 2 open, 2 resolved | Master › Open points |
| Visibility entries | 5 (VIS-01 to VIS-05) | Master › Multi-context visibility, Mock-ups (S-02, S-06) |

## ID prefixes in use

F, R, OP, VIS, ROLE, E, S, P, PAR, N, NFR, INT, LEG, ARC, T, PR
