# anti-ai-slop-writing (`jobjab-dev/anti-ai-slop-writing`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-Standard-emerald.svg)](skills/anti-ai-slop-writing/SKILL.md)

Progressive Disclosure Agent Skill for removing AI writing tells (`"not X, but Y"`, puffery, em-dash chains, uniform cadence, Thai translationese, and stock skeletons) from English and Thai prose across articles, social posts, emails, and newsletters.

For web UI design, UX microcopy, application code, and repo docs, see the companion skill [`jobjab-dev/anti-ai-slop-ui`](https://github.com/jobjab-dev/anti-ai-slop-ui).

## Quick start

```bash
npx skills add jobjab-dev/anti-ai-slop-writing
```

Install into a project using the local scripts or remote one-liner:

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/jobjab-dev/anti-ai-slop-writing/main/install.sh | bash -s -- --all
```

```powershell
# Windows PowerShell
.\install.ps1 --claude --cursor
.\install.ps1 --all
```

| Agent / IDE | Installed path | Source |
|---|---|---|
| Claude Code | `.claude/skills/anti-ai-slop-writing/` | `skills/anti-ai-slop-writing/` |
| Antigravity / Codex | `.agents/skills/anti-ai-slop-writing/` + `AGENTS.md` | `skills/anti-ai-slop-writing/` + `AGENTS.md` |
| Cursor | `.cursor/rules/anti-ai-slop-writing.mdc` | `adapters/cursor/anti-ai-slop-writing.mdc` |
| Windsurf | `.windsurf/rules/anti-ai-slop-writing.md` | `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` | `adapters/copilot/copilot-instructions.md` |
| Cline | `.clinerules/anti-ai-slop-writing.md` | `AGENTS.md` |
| Roo Code | `.roo/rules/anti-ai-slop-writing.md` | `AGENTS.md` |

## Progressive disclosure modules

`SKILL.md` keeps the core rewrite-and-rescan loop concise and routes the agent to load only the needed reference:

| File | Scope |
|---|---|
| [`skills/anti-ai-slop-writing/SKILL.md`](skills/anti-ai-slop-writing/SKILL.md) | Core workflow loop (max 4 re-scan passes), rules, and audit checklist |
| [`references/english-ai-tells.md`](skills/anti-ai-slop-writing/references/english-ai-tells.md) | Three-way `"not X, but Y"` triage, puffery catalog, false ranges, cadence, em-dash budget |
| [`references/thai-ai-tells.md`](skills/anti-ai-slop-writing/references/thai-ai-tells.md) | Thai negative parallelisms (`ไม่เพียงแต่...แต่ยัง...`), buzzwords (`ยกระดับ`, `ไร้รอยต่อ`), translationese |
| [`references/genre-registers.md`](skills/anti-ai-slop-writing/references/genre-registers.md) | Venue calibration for X, Reddit, LinkedIn, Facebook, Email, Blog, and Technical/Academic prose |

## Non-goals and limitations

- Covers prose style and register only; does not verify external facts or replace human fact-checking.
- Web UI components, CSS tokens, and software architecture rules live in [`anti-ai-slop-ui`](https://github.com/jobjab-dev/anti-ai-slop-ui).
- Language-specific word lists target English and Thai; structural tells (`not X, but Y`, triads, uniform cadence) apply broadly across languages.

## Repository layout

```text
.
├── AGENTS.md
├── LICENSE
├── README.md
├── install.ps1
├── install.sh
├── .gitignore
├── adapters/
│   ├── copilot/
│   │   └── copilot-instructions.md
│   └── cursor/
│       └── anti-ai-slop-writing.mdc
└── skills/
    └── anti-ai-slop-writing/
        ├── SKILL.md
        └── references/
            ├── english-ai-tells.md
            ├── genre-registers.md
            └── thai-ai-tells.md
```

## License

MIT — see [LICENSE](LICENSE).
