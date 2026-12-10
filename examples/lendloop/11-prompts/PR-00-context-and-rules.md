# PR-00 · Context and rules

> Save this as the permanent rules file of the repository (`CLAUDE.md` or `AGENTS.md`).

## Product
LendLoop is a mobile app where neighbours lend tools and household items to each other inside neighbourhood groups. No payments, no deposits: trust between neighbours. Users are adults.

## Source documents and hierarchy
The analysis lives in `docs/analysis/`. When documents disagree, the higher one wins:
1. Brief → 2. **Master (source of truth)** → 3. Visual guidelines, Mock-ups → 4. Processes, Solution design → 5. Compliance → 6. Architecture → 7. Test plan.

**Hand-off kit.** `docs/analysis/` holds the documents, `design/tokens.json` the design tokens, `design/assets/` the logo, fonts, icons and illustrations, and `design/mockups/` the mock-up images; the [navigable prototype](../prototype/index.html) shows the flows.

Read the [Project register (working rules)](../00-project-register.md) first: it holds the document status, the copies table and the counters, and it is kept up to date as the documents change.

## Glossary
Group, Item, Request, Loan, Owner, Borrower: see Master § 2. Owner and borrower are positions in a loan, not roles.

## Languages
Code in English: identifiers, comments, file and table names, API paths, log and commit messages. User-facing texts are never hard-coded: they live in the translation files, English first.

## IDs
Requirements use stable IDs: F (feature), R (rule), VIS (visibility across groups), S (screen), P (process), E (entity), PAR (parameter), N (notification), NFR, LEG, ARC, T (test). Reference them in commit messages, code comments on business rules, and test names (`T-031 rejects loans longer than PAR-02`).

## Working rules
- **Do not invent business rules.** If something is missing or ambiguous, stop and list the question with the related IDs.
- Every value listed in Solution design § 3 is a **parameter** read from configuration, never hard-coded.
- Nothing is hard-deleted: use cancelled states and write every state change to the audit log.
- **Design:** use only the tokens from `design/tokens.json` and the design-system components (PR-02); never hard-code a colour, font, size or spacing; build each screen as its mock-up in `design/mockups/`. If a screen needs something the design system lacks, stop and report it instead of improvising.
- Disabled actions always show their reason.
- **Permissions:** enforce every check on the server, never only in the app; least privilege by default; no feature is built without its rows in the permission matrix (Master § 3).
- Personal data: never expose an exact address before a loan is accepted (LEG-02).

## Definition of done
- Acceptance criteria of the prompt met.
- Listed tests (T-) implemented and passing.
- No new lint or type errors; accessibility checks pass on new screens.
- Short report: what was done, IDs covered, deviations or open questions.
