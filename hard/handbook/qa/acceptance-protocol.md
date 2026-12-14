# Evidence-driven acceptance protocol

Use after meaningful UI implementation or during an explicit review. In review-only tasks do not modify code without authorization. Adapt the procedure to the real rendering architecture.

## 1. Baseline and cases

Before changing behavior or shared visual layers, capture the target entry point, relevant existing checks, data/state, theme, viewport, input mode, and known failures when possible. Use the project's documented build and test commands; inspect package configuration or scripts rather than guessing commands. Do not install new heavy dependencies for verification without a material need.

Construct a case matrix from the user's acceptance criteria, negative constraints, touched components, actual data flow and must-preserve journeys.

| Case | Setup and action | Expected | Evidence | Status |
| --- | --- | --- | --- | --- |
| Core workflow | Start at real entry point, perform primary action | Correct result and visible feedback | Runtime observation or test | NOT REVIEWED |
| Rejected pattern | Inspect relevant shared and local variants | Prohibited motif absent, allowed exceptions intact | Search plus render | NOT REVIEWED |
| Failure recovery | Trigger a supported failure and retry | Error explains recovery, valid input retained | Runtime or integration test | NOT REVIEWED |
| Adaptive | Resize/rotate or change platform input as supported | No clipping, unreachable actions or lost context | Render and interaction | NOT REVIEWED |

Add cases for loading, empty, partial, stale, permission errors, long localized text, zoom or DPI, themes, keyboard, touch, controller, and reduced motion only where applicable. For destructive or paid actions, use test data or safe mocks rather than triggering real side effects. Test every critical user journey touched by a shared change, not just the first screen.

## 2. Execute independent checks

- Static: inspect changes, dependency/API compatibility, types, lint, existing unit or integration tests, build and asset/reference existence.
- Visual: render the actual target using the available browser, simulator, engine or app. Inspect images at equivalent state and size; look at full composition and detail. Check alignment, clipping, contrast, density, focal hierarchy, consistency and domain-specific assets. A screenshot from a mockup is not proof of production rendering.
- Interaction: execute the real control, navigation, state and recovery pathways. Confirm effects and persistence where required; a clickable-looking element is insufficient. Test repeated input, delayed results and invalid inputs as relevant.
- Accessibility: apply applicable platform conventions and documented standards; measure contrast and inspect semantics/focus where supported. Automated checks do not replace manual keyboard or assistive-technology checks.
- Performance: compare baseline and changed performance for affected real interactions using available tools. Do not invent FPS, timings, memory, or thresholds.
- Regression: compare affected screens and shared component variants. Account for nondeterministic timestamps, animation and content; never hide genuine regressions behind broad screenshot tolerances.

## 3. Fix and retest

Classify issues by actual impact: BLOCKER (core workflow impossible or critical integrity/security risk), HIGH (required behavior, accessibility, or explicit constraint fails), MEDIUM (material friction or incoherence), LOW (optional polish). Adjust severity to context. A single hard-gate failure blocks an overall PASS regardless of other successful cases.

Fix the governing layer first. Retest the failed case, then neighboring flows and the affected shared component variants. Avoid arbitrary iteration limits that leave known high-impact defects; also stop speculative polish once the contract is met. When tool access, credentials or environment prevent verification, document the blocker and remaining cases.

## 4. Report the real result

Use PASS, FAIL, NOT REVIEWED, BLOCKED, N/A, or UNKNOWN. PASS requires direct evidence appropriate to the claim. N/A requires a reason; unavailable tests are not N/A. Record command, exit status, target state, or observation, with artifact path when available. Do not fabricate screenshots, logs, test runs, file edits or metrics.

Summarize completed scope, before/after changes, test results, remaining defects and blockers. A prototype, static analysis or partial implementation must be labeled as such. Keep the report proportional to the task. Never describe the outcome as fully verified when required cases remain blocked.
