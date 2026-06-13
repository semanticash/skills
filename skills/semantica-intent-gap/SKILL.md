---
name: semantica-intent-gap
description: |
  Use when the user wants to run intent-gap analysis on the current
  pull request: compare captured user prompts against the committed
  diff to surface requested-but-missing work, unrequested code, or
  deferred trajectories. Triggers on phrases like "run intent-gap
  analysis", "analyze the intent gap for this PR", "did this PR
  miss anything from my prompts", "what unrequested changes are in
  this PR", "check if the captured intent matches the diff",
  "intent-gap analyze".
argument-hint: [optional base ref, e.g. origin/main]
x-semantica-managed: true
x-semantica-cli-version: SEMANTICA_CLI_VERSION_PLACEHOLDER
x-semantica-content-hash: sha256:PLACEHOLDER
---

# Semantica Intent-Gap

## Response format

Begin the first response with `Semantica Intent-Gap:` followed by a
blank line. Suppress the header on error early-exits so its
presence signals real output.

## Process

1. Determine the base ref:
   - User did not name a value: do not pass `--base`.
   - User named a value: validate against the safe-ref pattern
     below. If it does not match, tell the user the base shape is
     not supported and stop. Do not invoke the CLI.
2. Run `semantica skills intent-gap` (or
   `semantica skills intent-gap --base <validated-ref>` when the
   user named a base).
3. Print the command's stdout verbatim. The CLI emits one of:
   - `Intent-gap analysis recorded for PR #<n> (upload_id=...)`
   - `Intent-gap analysis already recorded for PR #<n> (upload_id=...)`
   - `Skipped: <reason>`
   - `Intent-gap analysis errored (<reason>); errored row recorded for PR #<n>`
4. If the CLI exits non-zero, print stderr verbatim and stop.

## Safe ref pattern

The skill invokes the CLI with `--base` only when the value
matches one of:

- `HEAD` (literal)
- A commit SHA: `[0-9a-f]{7,40}`
- A simple branch or tag name matching `[A-Za-z0-9_./-]{1,128}`,
  with no leading `-`, no leading `/`, no `..` substring, no
  whitespace, and none of the disallowed shell metacharacters
  listed below.

Disallowed shell metacharacters (any one of these in the ref
rejects it):

```
; & | $ ` \ " ' < > ( ) { } [ ] *
```

Anything else (file paths, function names, anything containing
`:` other than the standard `refs/heads/` form, or whitespace) is
rejected at the agent layer.

## Rules

- The findings themselves are written to the connected workspace,
  not to stdout. Do not invent a findings summary; the CLI output
  above is the entire reviewer-facing surface this skill produces.
- Do not pass arbitrary user text as the `--base` flag value. Use
  only the literal value the user typed, after validation.
- Do not add commentary, recap, or analysis after the CLI output.
- Do not run any other shell commands.
- If the CLI exits non-zero, print stderr verbatim and stop.
