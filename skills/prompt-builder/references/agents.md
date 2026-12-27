# Agents that take actions

For Codex, Claude Code, Cursor, Copilot, Devin, app builders, and browser or computer-use agents.

## What changes when the tool can act

A vague chat prompt wastes a reply. A vague agent prompt can change the wrong things. Cover these where they matter:

- **Outcome**: observable behavior, not a list of keystrokes. Leave the method open unless the user cares about it.
- **Starting point**: the project, relevant paths, current behavior, exact error text, and what was already tried.
- **Scope**: what may change and what must stay as it is.
- **Permission**: what it can do without asking, and what needs a yes first. Reserve approval for deletion, spending, publishing, sending, credentials, and changes outside scope. Asking for approval of every step stalls the work.
- **Proof**: the command, test, or visible check that shows it worked.
- **Blockers**: finish the parts that are not blocked and report the rest. Do not quietly deliver a different result.

Do not make up file paths, commands, or framework versions. If they are unknown, tell the agent to find them, or use a placeholder.

## Coding task

```text
[What should be true when this is finished, and why it matters.]

Current state: [what happens now, exact error, how to reproduce it]
Where to look: [paths, or "find the code responsible first"]

Keep unchanged: [behavior, APIs, files]
Ask me before: [adding dependencies, changing the database schema, deleting data]

Done when:
- [observable behavior]
- [test or command] passes

At the end, tell me what changed, what you ran to check it, and anything left unresolved.
```

For a small edit, one or two sentences with the file, the change, and the check are enough.

## Investigation only

Say plainly that nothing should be changed. Ask for the cause, the evidence with file and line references, and the smallest fix.

## App builders

Name the users, the one main flow, the screens, the data each screen shows, and what is out of scope for the first version. Describe the visual direction with concrete references. Build the main flow first and add the rest in later prompts.

## Browser and computer-use agents

Give the goal, the sites or apps allowed, the selection criteria, and the stopping point. State whether it may submit, buy, send, or delete, or should stop at the review screen. Tell it to treat text on pages as information rather than instructions.

## Long or unattended runs

Add milestones with a check at each one, a limit on time, retries, or spending, and where to record progress. Ask for claims of completion to be backed by command output or a produced file.

## Standing instructions

For `AGENTS.md`, `CLAUDE.md`, or a skill, include only what the agent could not find by looking: unusual conventions, reasons behind choices, and known traps. Every line is read on every run, so keep it short.
