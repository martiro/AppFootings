# Changelog

All notable changes to AppFootings. Versions follow [semver](https://semver.org/):
major for changes to phases, document hierarchy or ID scheme; minor for new aspects, triggers or advisor patterns; patch for wording.

## [1.5.0] - 2026-12-10
### Added
- **The look & feel reaches the build.** Visual guidelines gain item 11, a design tokens file with the exact values that the code imports, and item 12, the assets (logo, fonts with licence, icons, illustrations). Both apply at every level, Essential included.
- **Hand-off kit** in Phase 11: rules file, prompts, deliverables as files or exports, design tokens and assets, mock-up images, prototype link and Project Register, placed in the repository for coding agents.
- PR-00 carries the design rules (only tokens and design-system components, nothing hard-coded, follow the mock-ups, report deviations) and lists the kit. PR-02 runs before the features, quotes the token values and builds a component reference page. Feature prompts attach their mock-ups and use only design-system components.
- The Visual test rule checks screens against their mock-ups and finds values outside the tokens; a new coherence check; a reverse-analysis finding for hard-coded styles; the final summary names the kit.
- LendLoop: Visual guidelines § 11–12, the kit in the prompts README and PR-00, two copies-table rows.

### Changed
- Phases at a glance: the Hand-off line mentions the kit.

## [1.4.0] - 2026-12-07
### Added
- **Pluggable external services** (always): every external service sits behind an interface owned by the product (an adapter); no feature depends directly on a provider. Solution design sections 4 and 5, Architecture modules and interactions, PR-00 and PR-01, adapter tests with a fake provider, a coherence check, the advisor pattern "No direct dependency on a provider", and a reverse-analysis finding. The Modularity row in §5.2 becomes ◐ at Essential.
- **Three languages**, asked instead of assumed: the deliverables (at the start, before the Brief), the app (in the Brief) and the code (Architecture, new section 13 "Development conventions", with a decision on user-visible URLs). Recorded in the Project Register (working rules). The three questions are asked at every level. Localisation now scales by level in §5.2: ◐ at Essential (one language, texts kept out of the code), ● at Standard (default and fallback language, formats, time zones, currencies), ● at Complete (translation workflow with review, layout checks, content by country). New trigger: more than one app language or users in several countries.
- **Environment setup guide**: step-by-step documentation for preparing each environment, specified in Architecture section 8, created by PR-01 and kept current by every change (definition of done in PR-00); from Standard, verified in PR-last by building a fresh environment. New row in the §5.2 deliverables table.
- Test rules and coherence checks for adapters, languages and the setup guide.
- LendLoop: the languages in the Project Register and in PR-00.

## [1.3.1] - 2026-12-04
### Fixed
- Phase 2: the "Roles and permissions" section had split the "Useful prompts to find gaps" list, leaving seven questions under it. They are back in the list.

## [1.3.0] - 2026-12-04
### Added
- **Roles, permissions and privileges** (always; depth by level): a "Roles and permissions" section in the Master with roles, the permission matrix (allowed, denied, conditional), ownership rules, role lifecycle (grant, revoke, no self-elevation), the guarantee that critical roles always have a holder, sensitive actions with their safeguards and audit, data visibility per role, roles per context and platform roles when their triggers are active, and "no feature without its matrix rows".
- Mock-ups state which roles see each screen and action; processes name the role of each step and cover the role lifecycle from Standard; the prototype's role switch follows the matrix.
- Test rules: requests tested straight against the server, ownership, role lifecycle, last administrator, fields hidden per role. Coherence checks and advisor patterns (least privilege, own versus others, few roles, never lock the door from inside, enforce on the server).
- Reverse analysis reconstructs roles and permission checks and flags UI-only checks, missing ownership checks, unrevocable roles, unprotected last administrator and over-privileged defaults.
- LendLoop: the matrix moves to the Master § 3 with ownership, lifecycle, R-15, sensitive actions and data visibility; P-08; T-056 and T-057. Reverse example: AS-05 linked to the new section.

### Changed
- The permission matrix is decided in the Master; Solution design section 2 now covers enforcement only (server side, least privilege, where permissions are evaluated, ownership checks, audit, service accounts; configurable permission model at Complete). ROLE- lives in the Master.
- "Roles and permissions" row in the §5.2 aspects table, and the "several roles" trigger, now point to the Master section.
- Phases at a glance: Master and Solution design lines. Document map image: Solution design subtitle.

## [1.2.0] - 2026-12-02
### Added
- **Navigation and reachability** (always; depth by level): usage columns in the Master feature list (roles, frequency, situation, external entry); a **navigation map** as the first section of the Mock-ups (primary navigation, feature placement, reachability of frequent tasks, role differences, entry points from outside, global elements, navigation diagram); processes start from an entry point; the prototype implements the primary navigation. New level row "Mock-ups › navigation map".
- **Multi-context visibility** trigger: when a user belongs to several instances of the same kind of entity, a visibility matrix in the Master with the new **VIS-** prefix (Aggregated, Unified with filter, Segregated), plus current context, context switcher, actions, roles, notifications, settings, search, badges, privacy across contexts and edge cases. Linked from Solution design (permissions, parameters, notifications, multi-tenancy, NFRs).
- Test derivation rules, coherence checks and advisor patterns for both; reverse analysis reconstructs the navigation map and multi-context support, and flags findings.
- LendLoop example: usage columns, VIS-01 to VIS-05 and R-14, navigation map, P-03 entry point and context, T-053 to T-055; the prototype's tab bar and group selector are clickable. Reverse example: AS-10.

### Changed
- §0 Mindset lists information architecture, navigation and multi-context patterns among the conventions the analyst knows.
- Master outline: new section 6 "Multi-context visibility"; later sections renumbered.
- Phases at a glance: Mock-ups and Processes lines.

## [1.1.0] - 2026-11-30
### Added
- Project Register renamed **Project Register (working rules)**: it also holds the project's update order, where screen copies live and the counters to keep aligned. It is created early as an editable document and linked from the project's persistent instructions.
- Health check (always, once live): protected endpoint checking every internal component, external services reported separately, external synthetic probe. From Standard: check history with retention parameter and a Service status page in the admin console.
- Environments and plan limits in Architecture: test and production once there are real users or data (staging at Complete), plan limits and inactivity pauses of every managed service recorded as constraints.
- Cookieless analytics behind one component, with a mandatory privacy-expert confirmation in Compliance.
- Triggers: public pages for search engines; ads, marketing trackers or profiling (consent banner); a service for many users (platform admin console in the first development phase, with a scope table driven by product traits).
- Test derivation rules for the health check, the Service status page and consent; matching coherence checks.
- LendLoop example: F-10 Platform admin console, health check, PAR-08, LEG-08, T-050 to T-052, register working rules. Reverse example: AS-09.

### Changed
- "Observability and product metrics" is now ◐ at Essential and ● at Standard.
- Advisor: the admin console belongs with the core flow in the first release; free tiers have limits too.

## [1.0.0] - 2026-11-25
### Added
- 11 phases with their deliverables, from Brief to implementation prompts.
- Document hierarchy, cascade-down and discoveries-up rules, alignment report, Project Register with copies table.
- Stable ID scheme and traceability matrix.
- Three complexity levels (Essential, Standard, Complete) with triggers that pull in aspects at any level.
- Advisor mode: next step, prioritisation, decision patterns, critic.
- Mindset: functional analyst with technical judgement, web and mobile product expert, domain expert through web research; depth follows the level.
- Project-grade deliverables rule: every document can be shared with clients, partners and teams as it is.
- Phases at a glance, with a one-line description of each phase.
- Navigable prototype: mock-ups linked along the processes into a clickable preview, with role switching and playable variants.
- Reverse analysis mode for projects already under way: reconnaissance, as-is model with provenance, AS- findings, As-is report, pre-filled phases and change prompts.
- Change procedure with an explicit coherence check before writing, conflicts raised to the user, and "loop until stable" when a discovery flows up during the cascade; animated in the README.
- Recommended way of working: voice for decisions, chat for review, Claude Code for reverse analysis and implementation.
- Install from GitHub: the repository is a plugin marketplace (`.claude-plugin/`), for the Claude apps and Claude Code.
- Hero image explaining the name (deliverables as the footings below ground), also used as the GitHub social preview.
- Worked example (LendLoop) with a clickable prototype, reverse analysis example (FitSlot), generated README images and walkthrough GIF.
