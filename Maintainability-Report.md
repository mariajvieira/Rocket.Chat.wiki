# Project Maintainability Status Report — Rocket.Chat

## Overview

Based on three contributions to the Rocket.Chat open-source project:
- **Issue 1** — Refactor: Migrate Add Existing Channels Modal to `GenericModal`
- **Issue 2** — Feat: Show webhook script compilation status in Integrations editor
- **Issue 3** — Fix: Persist attachment collapsed state across channel switches

**Rating scale: 1 (very poor) → 5 (excellent)**

---

## 1. Source Code Quality — 4/5

The codebase is large but well-structured. TypeScript is used consistently, and the separation of concerns between hooks, components, and providers made all three issues straightforward to locate and implement. In Issue 1, a `// TODO: Use GenericModal` comment had been sitting in the code for an unknown amount of time, suggesting that known improvements are sometimes deprioritised. In Issue 3, the original `useCollapse` hook had a variable name typo (`collpaseByDefault`) that passed code review. These are minor but indicative of gaps in review rigour.

**Suggested improvement:** enforce stricter pre-merge review for hooks and shared UI primitives; address longstanding TODO comments via tracked issues.

---

## 2. Documentation — 3/5

The external developer portal covers PR conventions, changeset requirements, and the contribution flow at an adequate level. However, there is no client-side architecture overview — the component tree for messages, modal patterns, and provider hierarchy had to be inferred entirely from reading code. In Issue 1, the correct abstraction (`GenericModal`) was already documented via a TODO comment but not in any guide. In Issue 2, the fact that `scriptCompiled`/`scriptError` were already persisted server-side was only discoverable by reading server method code. The in-repo `CONTRIBUTING.md` is minimal and defers to an external site.

**Suggested improvement:** add a `docs/client-architecture.md` describing key abstractions; make the `CONTRIBUTING.md` self-contained.

---

## 3. Tooling & Dev Experience — 3/5

The monorepo setup (Turborepo, Yarn workspaces, ESLint, TypeScript, Changesets) is modern. The automated bot reviewer (CodeRabbitAI) provided fast and accurate feedback — in Issue 3 it caught both the `title_link` key collision risk and the missing `sessionStorage` try/catch. However, the dev environment requires MongoDB running with a replica set configured manually, which is not documented and caused a `MongoTopologyClosedError` that required independent diagnosis.

**Suggested improvement:** add a `scripts/start-mongo.sh` helper that starts MongoDB with the correct replica set configuration, and reference it in the setup docs.

---

## 4. Community Support — 4/5

The PR template is well-structured and sets clear expectations. The CodeRabbitAI bot provides immediate, specific feedback that partially compensates for slower human reviewer turnaround. The PR guidelines ("PR Rules") reflect a mature engineering culture with draft-first workflow, ownership rules, and size constraints. The main gap is that community PR reviews can be slow — acknowledged in the guidelines themselves — and there is no clearly visible triage process for community-submitted issues.

**Suggested improvement:** assign a rotating community PR reviewer; improve discoverability of `contrib: easy` issues.

---

## 5. Test Coverage — 2/5

The project has Jest unit tests and Playwright e2e tests, but the areas touched by all three issues had no pre-existing tests. In Issue 3, `useCollapse` had zero tests — a simple unit test asserting that `sessionStorage` is read on mount would have caught the original bug as a regression. In Issue 2, the compilation status UI had no test either. CI enforces that existing tests pass but does not gate on coverage for modified files, making it easy to ship fixes without tests.

**Suggested improvement:** add a per-file coverage gate in CI; add unit tests for `useCollapse` and integration tests for the compilation status UI as part of the respective PRs.

---

## Summary

| Artefact                  | Rating | Key Issue                                              |
|---------------------------|--------|--------------------------------------------------------|
| Source Code Quality       | 4/5    | Well-structured; minor typos and stale TODOs           |
| Documentation             | 3/5    | No client architecture overview; external-dependent    |
| Tooling & DX              | 3/5    | Modern stack; MongoDB setup not documented             |
| Community Support         | 4/5    | Strong bot review; slow human turnaround               |
| Test Coverage             | 2/5    | No tests on modified hooks or UI components            |

**Overall Maintainability: 3.2 / 5**