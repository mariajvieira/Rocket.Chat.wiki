# Project Maintainability Status Report: Rocket.Chat

## Overview

This assessment is based on hands-on experience implementing three contributions to the Rocket.Chat open-source project, focusing on the effort required to understand, modify, and validate the system:

- **Issue 1** — Refactor: Migrate Add Existing Channels Modal to `GenericModal`
- **Issue 2** — Feat: Show webhook script compilation status in Integrations editor
- **Issue 3** — Fix: Persist attachment collapsed state across channel switches

**Rating scale: 1 (very poor) → 5 (excellent)**

---

## 1. Source Code Quality — 4/5

The codebase is large but generally well-structured. TypeScript is used consistently, and the separation of concerns between hooks, components, and providers reduced the effort required to locate relevant logic and implement changes across all three issues. This modularity supports maintainability because it limits the scope of changes and lowers the risk of unintended side effects.

However, some signs suggest gaps in long-term code quality control. In Issue 1, a `// TODO: Use GenericModal` comment had remained unresolved, which suggests that known improvements are not always tracked or prioritised. In Issue 3, a typo in a shared hook (`collpaseByDefault`) passed code review, indicating limited rigour in reviewing reusable primitives. Although these issues are minor in isolation, they increase cognitive load and can make future maintenance more error-prone.

**Suggested improvement:** enforce stricter pre-merge review standards for shared hooks and UI primitives, and ensure that auto-created issues from TODOs are actually triaged and prioritized so they are not left unresolved.

---

## 2. Documentation — 3/5

The external developer portal adequately explains contribution workflows, PR conventions, and release processes. However, the absence of a client-side architecture overview significantly increased onboarding effort and the time required to implement changes safely. Important structures—such as the message component hierarchy, modal abstractions, and provider relationships—had to be inferred directly from the codebase.

This gap had a direct impact on maintainability. In Issue 1, the correct abstraction (`GenericModal`) was only discoverable through a TODO comment rather than through documentation. In Issue 2, understanding that `scriptCompiled` and `scriptError` were already persisted server-side required inspecting backend methods. As a result, even relatively small changes demanded additional exploration effort.

Additionally, the in-repo `CONTRIBUTING.md` is minimal and redirects readers to external documentation, which fragments the onboarding experience.

**Suggested improvement:** add a `docs/client-architecture.md` file describing key frontend abstractions and data flow, and make `CONTRIBUTING.md` more self-contained by including essential setup and architectural guidance.

---

## 3. Tooling & Dev Experience — 3/5

The project uses a modern tooling stack, including Turborepo, Yarn workspaces, TypeScript, ESLint, and Changesets. These tools support maintainability by promoting consistency and making it easier to manage a large monorepo. The automated reviewer (CodeRabbitAI) also improved the development experience by providing immediate and precise feedback. For example, in Issue 3 it identified both a potential `title_link` key collision and the absence of a `sessionStorage` error guard.

Despite this, the initial development setup introduced unnecessary friction. MongoDB needed to run with a properly configured replica set, but this requirement was not documented. This caused a `MongoTopologyClosedError` that had to be diagnosed independently, increasing setup time and raising the barrier for contributors.

**Suggested improvement:** provide a setup helper such as `scripts/start-mongo.sh` that starts MongoDB with the correct replica set configuration, and document it clearly in the onboarding guide.

---

## 4. Community Support — 4/5

The contribution process is well-defined, with a structured pull request template and clear guidelines that encourage high-quality submissions. The presence of automated review tooling partially offsets slow human feedback and helps contributors iterate faster.

However, human review turnaround can still be slow, as acknowledged in the project guidelines. This increases the time needed to validate and merge changes, which raises the overall cost of contribution. In addition, there is limited visibility into issue triage and prioritisation, making it harder for contributors to identify suitable tasks and understand contribution pathways.

**Suggested improvement:** introduce a rotating reviewer system to reduce PR backlog and improve the visibility of beginner-friendly issues, for example through clearer labelling and better filtering of `contrib: easy` tasks.

---

## 5. Test Coverage — 2/5

Although the project includes Jest unit tests and Playwright end-to-end tests, the areas modified in all three issues lacked prior test coverage. This weakens maintainability because it increases regression risk and requires more manual validation before changes can be considered safe.

In Issue 3, the `useCollapse` hook had no tests, even though a simple unit test verifying `sessionStorage` persistence would likely have prevented the bug. In Issue 2, the UI for script compilation status also lacked test coverage, meaning its correctness depended largely on manual checking. Furthermore, the CI pipeline does not enforce coverage thresholds for modified files, which makes it possible to merge changes without strengthening the surrounding safety net.

This makes future refactoring more expensive and more risky.

**Suggested improvement:** enforce per-file or diff-based coverage thresholds in CI, and require unit tests for shared hooks and integration tests for UI features as part of PR acceptance criteria.

---

## Summary

| Artefact | Rating | Key Issue |
|---------|--------|-----------|
| Source Code Quality | 4/5 | Strong structure; minor gaps in review discipline |
| Documentation | 3/5 | Missing architectural guidance increases onboarding effort |
| Tooling & Developer Experience | 3/5 | Modern stack; incomplete setup documentation |
| Community Support | 4/5 | Good contribution process; slow human review cycles |
| Test Coverage | 2/5 | Limited coverage increases regression risk |

**Overall Maintainability: 3.2 / 5**

An overall score of 3.2/5 indicates moderate maintainability. The project can be extended and modified without excessive difficulty, but doing so still requires non-trivial effort. The main sources of maintenance cost are not poor code structure, but rather insufficient architectural documentation and weak test coverage, both of which increase the time and risk involved in implementing and validating changes.
