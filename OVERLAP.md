# Skill Overlap Report

This report identifies the three pairs of skills in the repository with the most significant overlap in stated purpose and functionality.

## 1. browse vs gstack

These two skills are functionally identical and appear to be duplicates of the same documentation, likely maintained for aliasing or transition purposes.

- **What they share:** 100% of their stated purpose, preamble logic, tool requirements, and browser command reference. Both provide a headless Chromium environment for QA and dogfooding.
- **What differs:** Only the name and the file location.
- **Recommendation:** **Merge.** Delete the root-level `SKILL.md` (gstack) and keep `browse/SKILL.md` as the primary source of truth, or vice-versa.
- **Evidence:**
  - `browse/SKILL.md`: "Fast headless browser for QA testing and site dogfooding."
  - `SKILL.md`: "Fast headless browser for QA testing and site dogfooding."

## 2. qa vs qa-only

These skills represent a classic subset/superset relationship where one provides a read-only reporting variant of the other's full workflow.

- **What they share:** Both systematically test a web application using the `browse` tool, produce structured reports with health scores, screenshots, and reproduction steps. They use the same "WTF-likelihood heuristic" for self-regulation.
- **What differs:** `qa` is an active skill that "iteratively fixes bugs in source code, committing each fix atomically," whereas `qa-only` is "Report-only QA testing" that "never fixes code."
- **Recommendation:** **Clarify.** Keep both but explicitly state in the `qa` documentation that `qa-only` exists for users who only want the audit without automated fixes.
- **Evidence:**
  - `qa/SKILL.md`: "Systematically QA test a web application and fix bugs found."
  - `qa-only/SKILL.md`: "Report-only QA testing. Systematically tests a web application... but never fixes code."

## 3. guard vs careful

The `guard` skill is explicitly defined as a combination of `careful` and `freeze`, leading to a direct overlap in their protective purposes.

- **What they share:** Both provide destructive command warnings (rm -rf, DROP TABLE, force-push). `guard` includes 100% of the functionality of `careful`.
- **What differs:** `guard` adds "directory-scoped edits" (by incorporating the `/freeze` skill), making it a broader safety wrapper than the focused destructive-command checking of `careful`.
- **Recommendation:** **Merge.** Make `guard` the primary safety mode and treat `careful` and `freeze` as specialized flags or sub-modes within it to reduce user confusion.
- **Evidence:**
  - `guard/SKILL.md`: "Full safety mode: destructive command warnings + directory-scoped edits. Combines /careful ... with /freeze."
  - `careful/SKILL.md`: "Safety guardrails for destructive commands. Warns before rm -rf, DROP TABLE, force-push, git reset --hard..."
