# LendLoop: Implementation prompts

Target agent: a coding agent working in the repository (neutral form, with the rules file named `CLAUDE.md` / `AGENTS.md`).

**Hand-off kit**, placed in the repository: the analysis documents in `docs/analysis/`, the design tokens in `design/tokens.json` and the assets in `design/assets/` ([Visual guidelines](../03-visual-guidelines.md) § 11–12), the mock-up images in `design/mockups/`, the [prototype](../prototype/index.html) and the [Project register](../00-project-register.md). PR-02 (design system) runs before any feature prompt.

| ID | Prompt | Phase | Features |
|---|---|---|---|
| [PR-00](PR-00-context-and-rules.md) | Context and rules → permanent rules file | — | all |
| PR-01 | Project foundation and architecture | 1 | — |
| PR-02 | Design system | 1 | — |
| PR-03 | Identity and groups | 1 | F-01, F-02 |
| PR-04 | Catalogue | 1 | F-04 |
| [PR-05](PR-05-borrowing.md) | **Borrowing** | 1 | F-03 |
| PR-06 | Loans, chat and notifications | 1 | F-05, F-06, F-07 |
| PR-09 | Platform admin console | 1 | F-10 |
| PR-07 | Group rules and reliability record | 2 | F-08, F-09 |
| PR-08 | Testing and hardening | 1–2 | all |

Only PR-00 and PR-05 are written out in this example.
