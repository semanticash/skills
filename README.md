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
| `semantica-intent-gap` | Run intent-gap analysis on the current PR: surface requested-but-missing work, unrequested code, or deferred trajectories | `semantica skills intent-gap` |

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

For cross-agent handoff, source and target are separate choices.
`semantica handoff --write --from claude-code` builds a bundle
from the most recent Claude Code session in the repo, even if the
current agent is Cursor, Gemini, Copilot, or Kiro. To launch a
specific target agent from the terminal, use
`semantica handoff continue --agent <provider>`.

## Install

The standard install fetches the SKILL.md files from this repo
on GitHub and writes them into every detected agent skills
directory:

```sh
semantica skills install
```

The installer fetches from the protected `main` branch of this
repo. It writes to all detected user-global agent skills
directories: Claude Code (`~/.claude/skills/`), Cursor
(`~/.cursor/skills/`), Gemini CLI (`~/.gemini/skills/`), GitHub
Copilot CLI (`~/.copilot/skills/`), and Kiro
(`~/.kiro/skills/`). It silently skips any whose home directory is
absent.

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

## Commands

These skills are backed by Semantica CLI commands:

- `semantica skills install` installs the latest SKILL.md files
  from this repo into detected agent skills directories.
- `semantica skills uninstall` removes Semantica-managed
  installed skills.
- `semantica skills handoff` is the hidden backing command used
  by `semantica-handoff`. Users normally invoke the skill or run
  `semantica handoff --write`; add `--from <provider>` to source
  a different recent provider session.
- `semantica skills explain <ref>` is the hidden backing command
  used by `semantica-explain`. It returns structured JSON for the
  skill to render.
- `semantica skills intent-gap` is the hidden backing command used
  by `semantica-intent-gap`. It mirrors `semantica intent-gap
  analyze` and accepts `--base <ref>` to override the auto-detected
  base branch.

For direct CLI usage, prefer `semantica handoff --write`,
`semantica handoff --write --from <provider>`,
`semantica handoff continue --agent <provider>`, and the normal
explain flow in the Semantica CLI.

## Contributing

See [`docs/AUTHORING.md`](docs/AUTHORING.md) for the SKILL.md
conventions Semantica skills follow (frontmatter shape, ownership
marker, content hash, response-header pattern).

## License

MIT. See [`LICENSE`](LICENSE).
