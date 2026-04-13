# OTS-implementer

OTS-implementer is a Claude Code startup command.

It does not replace `session-start`.

It is a separate upgraded command designed to behave like `session-start`, but with stronger logic for research, contradiction checking, design discipline, cost-aware routing, deterministic proof, and enterprise SaaS posture.

## What it does

When you run `/ots-implementer`, it should:

- inspect the current repo
- check provider and environment availability
- confirm role boundaries
- confirm routing logic
- confirm proof rules
- confirm enterprise SaaS posture
- print a compact checklist
- print an Active Context section
- ask:

`What is the first task for this session?`

It should not begin implementation immediately on invocation.

## What happens after you give a task

After the user gives a task, the command should move through:

research -> contradiction -> gate -> design -> implementation -> proof

## What it is not

This repo is command-only.

It is not the full autonomous control plane implementation.
It is not a replacement for `session-start`.
It is not supposed to scaffold 70+ implementation files inside itself.

## Expected repo contents

This repo should only contain:

- `.claude/commands/ots-implementer.md`
- `README.md`

plus normal git internals.

## Usage

**Install on any server (one-liner):**

```bash
mkdir -p ~/.claude/commands && curl -o ~/.claude/commands/ots-implementer.md \
  https://raw.githubusercontent.com/jurand1991/OTS-implementer/master/.claude/commands/ots-implementer.md
```

This installs `/ots-implementer` globally for the current user on that server.

**Or copy from a local clone:**

```bash
mkdir -p .claude/commands
cp /path/to/ots-implementer/.claude/commands/ots-implementer.md .claude/commands/
```
