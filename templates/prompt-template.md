# Prompt Template

## Task
Describe the exact outcome you want.

## Context
List only relevant files, constraints, and existing behavior.

## Requirements
- Functional requirements
- Non-functional requirements
- Constraints (dependencies, style, compatibility)

## Output Format
Specify format: patch, summary, checklist, tests.

## Verification
Define checks to run and pass criteria.

## Example
Task: Add pagination to endpoint X.
Context: API in src/api/users.ts, tests in tests/users.test.ts.
Requirements: Backward compatible, default page size 20.
Output: Code patch + test updates + short rationale.
Verification: All tests pass, lint clean.
