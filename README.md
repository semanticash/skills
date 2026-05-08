# Semantica Skills

Cross-agent skills for [Semantica](https://github.com/semanticash/cli):
explain commits using captured prompts, playbooks, and AI/human
attribution; hand off context to fresh sessions with redaction.

These are [Anthropic Agent Skills](https://agentskills.io)-compatible
`SKILL.md` files. Each skill is a thin invocation surface that shells
out to a hidden `semantica skills <name>` command in the Semantica
CLI. The CLI does the deterministic work; the skill body is the
natural-language entry point that agents match against user input.

## Skills (planned for v1)

| Skill | Purpose | Backing CLI command |
|---|---|---|
| `semantica-handoff` | Start a fresh session preserving the current task context (same agent or different) | `semantica skills handoff` |
| `semantica-explain` | Explain a commit using local capture, teammate provenance via the API when available, or a redacted diff summary fallback | `semantica skills explain` |

Skill IDs (the frontmatter `name`, the directory name, and the
trigger the agent matches on) carry the `semantica-` prefix so
they are unambiguous in an installed skills set. The backing CLI
commands stay unprefixed because they already live under the
`semantica skills` namespace.

`semantica-handoff` is authored in this repo but is not yet
installable through the CLI. `semantica-explain` is still planned.
The CLI's `semantica skills install` will pull installable skills
from a tagged release once the install/uninstall plumbing exists.

## Install

Once the first release is tagged, install via the Semantica CLI:

```sh
semantica skills install
```

That writes the user-global SKILL.md files for each agent the CLI
detects on this machine. See the CLI docs for per-agent paths and
`semantica skills install --help` for options.

Direct install (clone the repo into your agent's user-level skills
path) is also supported once the SKILL.md files exist; this is the
fallback for offline or non-standard setups.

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
