# Modes And Workflows

## Why Modes Matter
Different modes optimize for different outcomes: speed, safety, depth, or clarity.

## Common Modes

### Plan Mode
- Use when: requirements are complex or unclear.
- Output: ordered steps, risks, assumptions, validation plan.
- Benefit: reduces rework and hidden coupling.

### Build Mode
- Use when: requirements are clear and scoped.
- Output: implemented code and targeted changes.
- Benefit: high velocity.

### Review Mode
- Use when: code quality and regressions are primary concern.
- Output: findings by severity, file-level evidence, test gaps.
- Benefit: catches risk early.

### Debug Mode
- Use when: behavior is wrong or flaky.
- Output: root cause hypothesis, repro steps, fix, regression test.
- Benefit: systematic troubleshooting.

### Refactor/Edit Mode
- Use when: behavior should stay the same but code quality should improve.
- Output: cleaner structure, naming, modularity, unchanged behavior.
- Benefit: maintainability.

## Fleet Modes (Workshop Topic)
Use "fleet modes" as the umbrella term for tool-specific modes across Copilot, Codex, and ClaudCode.

## Recommended Workflow
1. Plan for 3-5 minutes.
2. Implement smallest viable change.
3. Review findings and risks.
4. Verify with tests.
5. Document what changed and why.
