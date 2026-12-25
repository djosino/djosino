# Values and way of working

**English** · [Português](../pt-br/como-trabalho.md) · [Back to profile](../README.md)

## What I value

- **Clarity:** code, documentation and decisions should make sense to whoever comes next.
- **Ownership:** delivery includes tests, security and how the system behaves in production.
- **Simplicity:** I prefer few dependencies and solutions the team can maintain.
- **Care with data:** I collect what is needed, protect personal data and keep secrets out of the code.
- **Continuous learning:** when a mistake teaches something, it becomes a rule and, when possible, a test.

## How I run a project

1. **Understand:** what problem is behind the request, who it affects and what defines success.
2. **Plan:** scope is agreed with the people involved, and larger changes start with a written proposal, design and tasks.
3. **Build:** small deliveries, with tests and review.
4. **Operate:** monitoring with metrics and alerts, incident response, fixes and updates.

## How I use AI

I use AI to move faster without handing over responsibility for the result.

### In development

I prepare the repository before delegating work to an agent. This setup, known as a *harness*, brings together what guides, limits and verifies the agent's work:

- **Context:** `AGENTS.md`, rules and documentation record the project's conventions.
- **Specification:** larger changes have written goals, decisions and tasks before any code.
- **Limits:** permissions block risky actions or require confirmation.
- **Verification:** tests, code analysis and security checks run automatically, in continuous integration or before the agent completes the task.
- **Constant learning:** mistakes and discoveries return to the repository as a rule, documentation or a test. The harness itself is reviewed as the project evolves.

**Adoption in my projects:** of the 16 active in the 60 days before December 24, 2026, 11 (69%) have versioned agent instructions. In 7 (44%), the harness is complete, with all five items above, and was updated in December.

### In products

Model output is validated, and sensitive actions depend on human approval.
