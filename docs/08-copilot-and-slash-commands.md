# Copilot And Slash Commands

## Why This Matters
Slash commands speed up prompting by giving the assistant a clear intent before your natural-language request.

## Fast Rule
Use /help first in your tool to see the exact commands available in your version.

## GitHub Copilot Chat Command Patterns
Command availability can vary by IDE, extension version, workspace setup, and enabled chat participants.

### Commonly Used Chat Commands
- /explain: Ask for explanation of selected code or errors.
- /fix: Ask for a direct fix proposal.
- /tests: Generate or improve tests.
- /new: Scaffold a new file or component from a prompt.
- /doc: Generate or improve documentation.

## Commands Like /init
Some code-agent tools provide an /init-style command to bootstrap project guidance files and initial context.

### Typical /init Outcome
- Creates initial instruction/context files.
- Captures project conventions and coding rules.
- Gives the assistant a stronger baseline for future tasks.

### Good /init Follow-Up Prompt
After init, ask for:
1. Project summary
2. Build and test commands
3. Coding standards
4. High-risk areas to review first

## Practical Workshop Exercise
1. Run one task with plain natural language.
2. Run same task with a slash command plus structured prompt.
3. Compare speed, quality, and number of revisions.

## Example Prompt Flow
- /init then: "Create a short contributor guide for this repo, include setup, run, test, and review checklist."
- /tests then: "Generate tests for edge cases in user input validation and explain coverage gaps."
- /fix then: "Fix the failing test and keep behavior backward compatible."

## Safety Notes
- Always review generated edits before commit.
- Run tests and lint checks after assistant-generated changes.
- Keep prompts scoped to reduce unintended edits.
