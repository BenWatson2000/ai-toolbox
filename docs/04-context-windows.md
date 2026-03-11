# Context Windows

## What It Means
A context window is the amount of text and code the model can effectively process in one interaction.

## Why It Matters
- Larger context can improve coherence across files.
- Too much irrelevant context can lower quality.
- Higher context usage can increase latency and cost.

## Practical Strategy
- Include only relevant files and excerpts.
- Prefer concise summaries plus precise snippets.
- Re-anchor often: restate goal and acceptance criteria.
- Split large tasks into smaller scoped passes.

## Context Packing Checklist
- Task statement is explicit.
- Constraints are listed.
- Inputs are current and minimal.
- Expected output format is defined.
- Verification steps are included.

## Workshop Exercise
Run the same task twice:
1. Overloaded context
2. Minimal targeted context
Compare quality, speed, and number of corrections required.
