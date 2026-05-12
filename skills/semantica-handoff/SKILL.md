---
name: semantica-handoff
description: |
  Use when the user wants to start a fresh agent session preserving
  the current task context. Both same-agent (the current session is
  getting too large or context is full) and cross-agent (handing
  off to a different agent) are in scope. Triggers on phrases like
  "hand off this session", "context is getting full", "start a
  fresh session", "continue this in a new session", "pass this to
  another agent", "I want to switch agents but keep the context".
x-semantica-managed: true
x-semantica-cli-version: SEMANTICA_CLI_VERSION_PLACEHOLDER
x-semantica-content-hash: sha256:PLACEHOLDER
---

# Semantica Handoff

## Response format

Begin the first response with `Semantica Handoff:` followed by a
blank line. Suppress the header on error early-exits so its
presence signals real output.

## Process

1. If the user explicitly names one source provider, run
   `semantica skills handoff --from <provider>`. Otherwise run
   `semantica skills handoff`.
2. Print the command's stdout verbatim. The CLI emits two lines:
   the path the bundle was saved to, and the next-step instruction
   for the user.

Recognized source provider IDs are:

- `claude-code`
- `cursor`
- `gemini-cli`
- `copilot`
- `kiro-cli`
- `kiro-ide`

Map common user names to those IDs:

- Claude or Claude Code: `claude-code`
- Cursor: `cursor`
- Gemini or Gemini CLI: `gemini-cli`
- Copilot or GitHub Copilot: `copilot`
- Kiro CLI: `kiro-cli`
- Kiro IDE: `kiro-ide`

## Rules

- Do not read or summarize `.semantica/handoff.md`. The handoff is
  file-first by design; the bundle is meant to be read by the next
  agent session, not echoed back into this one.
- Only pass `--from` with one of the provider IDs listed above.
  Do not pass arbitrary user text as a flag value.
- Do not add commentary, recap, or analysis after the CLI output.
- Do not run any other shell commands.
- If the CLI exits non-zero, print stderr verbatim and stop.
