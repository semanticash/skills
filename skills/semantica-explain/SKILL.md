---
name: semantica-explain
description: |
  Use when the user wants to understand a commit: what changed,
  why, and (when Semantica has the data) any captured prompt or
  rationale that drove it. Triggers on phrases like "explain this
  commit", "what was the intent behind <ref>", "why was this
  changed", "summarize <commit>", "what does <ref> do".
argument-hint: <commit ref, defaults to HEAD>
x-semantica-managed: true
x-semantica-cli-version: SEMANTICA_CLI_VERSION_PLACEHOLDER
x-semantica-content-hash: sha256:PLACEHOLDER
---

# Semantica Explain

## Response format

Begin the first response with `Semantica Explain:` followed by a
blank line for `mode: provenance` and `mode: git-only` (the modes
that produce real output). For `mode: provenance`, print the
header on its own line, then `human_text` verbatim below it; do
not modify, recap, or annotate `human_text`. Suppress the header
on error early-exits and on `mode: blocked` and `mode: not-found`
so its presence signals a real result.

## Process

1. Determine the ref:
   - User did not name a value: use `HEAD`.
   - User named a value: validate against the safe-ref pattern
     below. If it does not match, tell the user the ref shape is
     not supported and stop. Do not invoke the CLI.
2. Run `semantica skills explain "<validated-ref>"`.
3. If the CLI exits non-zero, print stderr verbatim and stop.
4. Otherwise parse the JSON on stdout and branch on the `mode`
   field:
   - `provenance`: print the response header, then print
     `human_text` verbatim below it. No commentary, no recap.
   - `git-only`: print the response header, render
     `commit_metadata` (hash, author, date, subject), then
     summarize `diff_excerpt` in 2-3 sentences citing specific
     files. End the summary with the footer that matches
     `fallback_reason`:
     - `not_in_remote`: `(diff-only summary; no remote Semantica playbook was available for this commit)`
     - `remote_unavailable`: `(diff-only summary; Semantica capture may exist remotely but could not be fetched)`
     - `remote_not_attempted`: `(diff-only summary; local provenance was unavailable, and remote provenance was not queried)`
   - `blocked`: suppress the response header and print exactly
     this single-line message, with `<reason>` replaced by the
     JSON `reason` field and `<ref>` replaced by the validated
     ref:

     ```
     Semantica could not safely render this diff (reason: <reason>). Inspect with git show <ref> in your own terminal if needed.
     ```
   - `not-found`: suppress the response header and print the
     JSON `message` field verbatim.

## Safe ref pattern

The skill invokes the CLI only when the ref matches one of:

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

Anything else (file paths, function names, `<file>:<lines>`
inputs, anything containing `:` or whitespace) is rejected at
the agent layer. The CLI also runs `git rev-parse --verify`
before doing any work, so unresolvable refs surface as
`mode: not-found` with `reason: ref_not_resolvable`.

## Rules

- Do NOT modify the CLI output for `mode: provenance`. Print
  `human_text` exactly as returned.
- Do NOT call `git`, `git blame`, or any other shell command.
  The CLI does git work itself; the only shell call this skill
  makes is the single `semantica skills explain` invocation.
- Do NOT pass refs the agent constructed from natural language.
  Use only the literal value the user typed (or `HEAD`).
- Do NOT add commentary, recap, or analysis beyond the
  per-mode rendering above. The agent's job is to render the
  CLI's structured output, not to reinterpret it.
- For `mode: git-only`, the agent summarizes the
  CLI-redacted diff returned in `diff_excerpt`. Do not infer
  context that is not in the diff or metadata.
- If the CLI exits non-zero, print stderr verbatim and stop.
