# Foundations

## Goal
Build practical judgment for using AI tools in software workflows.

## Core Principles
- Be specific about scope, constraints, and desired output format.
- Start with planning for non-trivial tasks.
- Keep context focused: include only relevant files and requirements.
- Verify results with tests, lint checks, and manual review.
- Treat AI output as a draft until validated.

## Common Failure Modes
- Vague prompts produce generic output.
- Too much context creates noisy responses.
- Skipping review introduces regressions.
- Missing acceptance criteria causes rework.

## Good Prompt Skeleton
1. Task and goal
2. Constraints
3. Inputs (code, docs, links)
4. Output format
5. Verification steps

## Practical Rule
Use a simple loop: Plan -> Implement -> Verify -> Reflect.
