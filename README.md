# Semantica Skills

Cross-agent skills for [Semantica](https://github.com/semanticash/cli):
explain commits using captured prompts, playbooks, and AI/human
attribution; hand off context to fresh sessions with redaction.

These are [Anthropic Agent Skills](https://agentskills.io)-compatible
`SKILL.md` files. Each skill is a thin invocation surface that shells
out to a hidden `semantica skills <name>` command in the Semantica
CLI. The CLI does the deterministic work; the skill body is the
natural-language entry point that agents match against user input.

## Skills

| Skill | Purpose | Backing CLI command |
|---|---|---|
| `semantica-handoff` | Start a fresh session preserving the current task context (same agent or different) | `semantica skills handoff` |
| `semantica-explain` | Explain a commit using local capture, teammate provenance via the API when available, or a redacted diff excerpt fallback | `semantica skills explain` |

Skill IDs (the frontmatter `name`, the directory name, and the
trigger the agent matches on) carry the `semantica-` prefix so
they are unambiguous in an installed skills set. The backing CLI
commands stay unprefixed because they already live under the
`semantica skills` namespace.

The `semantica-explain` backing command walks a layered fallback:
local Semantica capture first, then teammate provenance via the
workspace API when the repo is connected, then a redacted git
diff excerpt for commits with no Semantica record. The SKILL.md
file dispatches on `mode` and does not need to change as more
fallback paths are added.

## Install

The standard install fetches the SKILL.md files from this repo
on GitHub and writes them into every detected agent skills
directory:

```sh
semantica skills install
```

Release builds of the CLI pull `refs/tags/<cli-version>`; dev
builds pull `refs/heads/main`. The installer writes to all
detected user-global agent skills directories: Claude Code
(`~/.claude/skills/`), Cursor (`~/.cursor/skills/`), Gemini CLI
(`~/.gemini/skills/`), GitHub Copilot CLI
(`~/.copilot/skills/`), and Kiro (`~/.kiro/skills/`). It silently
skips any whose home directory is absent.

For development or offline installs, point at a local checkout
of this repo:

```sh
semantica skills install --source ./skills
```

See `semantica skills install --help` for options.

To remove Semantica-managed skills:

```sh
semantica skills uninstall
```

## What this repo doesn't have

- Application code. Just SKILL.md files and docs.
- Skill bodies that read the user's filesystem, construct shell
  strings from user input, or run arbitrary commands. The only
  shell call a skill makes is the single `semantica skills <name>`
  command that backs it. The one carve-out is the `explain`
  skill's git-only fallback, where the agent summarizes a diff the
  CLI has already redacted and returned in JSON; everything else
  is render-only.
- Tier policy. The CLI calls Semantica's API for cross-user
  features; the API decides what to return. Skills don't know
  about pricing.

## Contributing

See [`docs/AUTHORING.md`](docs/AUTHORING.md) for the SKILL.md
conventions Semantica skills follow (frontmatter shape, ownership
marker, content hash, response-header pattern).

## License

MIT. See [`LICENSE`](LICENSE).
