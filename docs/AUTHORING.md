# Authoring Semantica skills

Notes for skill contributors. Mirror the conventions here when adding
or modifying a skill so the CLI's install/uninstall logic keeps
working.

## Layout

```
skills/<skill-name>/SKILL.md
```

One directory per skill. The directory name matches the frontmatter
`name` field. No nested skills; no per-agent variants in v1.

## Frontmatter

Every Semantica SKILL.md carries this shape at the top:

```yaml
---
name: semantica-<skill>
description: <verbose, multi-trigger natural-language description>
x-semantica-managed: true
x-semantica-cli-version: <CLI version that wrote this file>
x-semantica-content-hash: sha256:<hex>
---
```

- `name` and `description` are the standard Agent Skills fields.
  Skill IDs use the `semantica-<skill>` form (e.g.
  `semantica-handoff`) and the directory name on disk matches.
- `x-semantica-managed: true` only marks the file as a
  Semantica-owned candidate. It is not, on its own, permission to
  remove or overwrite the file: the CLI's install and uninstall
  commands must also verify the whole-file content hash matches
  `x-semantica-content-hash` before they touch the file. If the
  hash does not match, the file has been edited by the user (or
  another tool) and the CLI refuses to act unless the user passes
  `--force`.
- `x-semantica-cli-version` records which CLI version wrote the file.
- `x-semantica-content-hash` is a sha256 of the file with the
  `x-semantica-content-hash` line replaced by a fixed placeholder
  before hashing (placeholder is literally
  `x-semantica-content-hash: sha256:PLACEHOLDER`). The hash covers
  all of the frontmatter (including `name`, `description`, and any
  trigger metadata) plus the entire body, so any edit shows up.

When you author a new SKILL.md by hand, leave the
`x-semantica-cli-version` value as
`SEMANTICA_CLI_VERSION_PLACEHOLDER` and the
`x-semantica-content-hash` line as `sha256:PLACEHOLDER`. The CLI's
install tooling stamps both at install time: the real CLI version
goes into the version field, then the hash is computed over the
file with the hash line itself replaced by the same placeholder.

## Body conventions

- The first response of an invocation begins with `Semantica
  <SkillName>:` followed by a blank line. Suppress the header on
  error early-exits so its presence signals a real result.
- Each skill body invokes at most one `semantica skills <name>`
  command. The CLI does the work; the skill renders. The exception is
  `semantica-explain` in git-only mode, where the agent may summarize
  the CLI-redacted diff returned in JSON.
- Don't read the agent's filesystem, run other shell commands, or
  construct shell strings from user input.
- Validate any user-provided argument (refs, paths, etc.) against
  an explicit pattern before invoking the CLI. The skill rejects
  non-matching input rather than trying to sanitize.

## Description as the autocomplete surface

The frontmatter `description` is what the agent matches against
the user's natural-language input. Write it verbose enough to
cover the realistic phrasings users will type. Bullet-list trigger
phrases inline.

## Response shapes

The backing CLI commands return JSON. The skill body parses
`mode` and renders per-mode. Modes are stable across CLI versions;
new modes only get added (existing ones don't change shape).

See each skill's SKILL.md for the specific modes and how to
render them.

## Testing

Before merging a skill change:

- Verify the SKILL.md still parses as YAML frontmatter + markdown.
- Verify the `x-semantica-managed` and content-hash fields are
  present (the CLI's install command refuses files missing them).
- Run the skill in at least one supported agent and confirm the
  response header shows up.

## License

Contributions are accepted under the same MIT license as the rest
of the repo.
