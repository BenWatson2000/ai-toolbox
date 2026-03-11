# Tools Overview

## Tool Comparison

### GitNexus
- Best for: Git-centric workflows, repository navigation, and collaboration context.
- Strengths: Helpful when tasks are tied to branch state, history, and PR flow.
- Watch-outs: Ensure outputs are validated against current branch and CI rules.

### GitHub Copilot
- Best for: In-editor coding help, iterative edits, and code explanation.
- Strengths: Fast inner-loop support while writing or modifying code.
- Watch-outs: Confirm generated code matches project conventions.
- Links:
  - https://github.com/features/copilot
  - https://docs.github.com/en/copilot

### Codex
- Best for: Structured coding tasks, larger changes, and agentic workflows.
- Strengths: Useful for implementation plus reasoning over files and tasks.
- Watch-outs: Keep requirements explicit to avoid broad or off-target edits.
- Links:
  - https://openai.com/codex/

### ClaudCode
- Best for: Drafting, explaining, and iterating on implementation ideas.
- Strengths: Good for reasoning-heavy prompts and transformation tasks.
- Watch-outs: Keep task boundaries and verification criteria clear.
- Links:
  - Add official product link used in your workshop

### Playwright
- Best for: End-to-end testing, browser automation, and UI regression checks.
- Strengths: Cross-browser automation, trace viewer, robust test runner, and parallel execution.
- Watch-outs: Test reliability depends on stable selectors and good test isolation.
- Links:
  - https://playwright.dev/
  - https://playwright.dev/docs/intro

### Pixel Agents
- Best for: Multi-step agent workflows, orchestration, and task automation across development activities.
- Strengths: Useful for chaining planning, implementation, and validation steps in one flow.
- Watch-outs: Keep guardrails explicit to avoid over-broad actions in automated runs.
- Links:
  - Add official Pixel Agents product link used in your workshop
  - Add official Pixel Agents docs link

### UI-UX Pro Max Skill Next Level Builder Tool
- Best for: Rapid UI concepting, UX flow iteration, and high-polish interface drafting.
- Strengths: Accelerates ideation-to-prototype workflow and helps compare visual directions quickly.
- Watch-outs: Validate accessibility, responsiveness, and design-system consistency before shipping.
- Links:
  - Add official product link used in your workshop
  - Add official docs link

## Selection Heuristics
- Use lightweight in-editor help for small edits.
- Use planning-first workflows for multi-file changes.
- Use review-focused modes when quality risk is high.
- Use Playwright when validating real user flows in the browser.
- Use Pixel Agents when you want repeatable multi-agent workflows with clear stages.
- Use this UI/UX builder tool when your priority is design exploration and prototype velocity.
