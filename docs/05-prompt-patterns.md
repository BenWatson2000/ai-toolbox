# Prompt Patterns

## 1) Implementation Prompt
Goal: Implement feature X in file Y.
Constraints: Keep API unchanged, no new dependencies.
Input: Relevant files and acceptance criteria.
Output: Patch + short rationale + test plan.

## 2) Review Prompt
Goal: Review this change for bugs and regressions.
Constraints: Focus on severity-first findings.
Input: Diff and key files.
Output: Findings with evidence and test gaps.

## 3) Refactor Prompt
Goal: Improve readability and maintainability without behavior changes.
Constraints: Preserve external contracts.
Input: Current module and test coverage.
Output: Refactor patch + safety checks.

## 4) Debug Prompt
Goal: Identify root cause of issue X.
Constraints: Minimize speculative fixes.
Input: Error logs, repro steps, relevant code.
Output: Cause, fix, regression test.

## Prompt Anti-Patterns
- "Fix this" with no context.
- Asking for broad rewrites without constraints.
- No acceptance criteria.
- No verification requested.
