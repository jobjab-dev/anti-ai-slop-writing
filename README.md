# anti-ai-slop-writing

Universal, language-agnostic AI Agent Skill for stripping LLM writing tells from prose in **any language**—without flattening human voice or inventing facts.

> **Companion skill:** For web UI design, UX microcopy, clean code diffs, and repository docs/commits, use [`jobjab-dev/anti-ai-slop-ui`](https://github.com/jobjab-dev/anti-ai-slop-ui).

## What It Catches

- **Structural tells:** Negative parallelism (`not X, but Y` and escape hatches like `more than`, `beyond`, `at its core`), punchy one-line closers, throat-clearing intros, strawman opponents, forced three-item symmetry, uniform sentence cadence (±4 words), excessive em-dashes (>1 per ~150 words), stacked modifiers, `-ing` tack-ons, decorative `**Bold:**` bullets, hedged both-sidesing, and chatbot residue.
- **Lexical bloat & translationese:** Inflated hype verbs/nouns/adjectives, avoided copulas (`serves as` instead of `is`), vague authority claims (`experts say`), literal English calques in non-English text, dropped zero-pronouns, textbook honorific stiffness, and unnecessary corporate loanwords.
- **Register mismatches:** Calibrates output to 7 global venues (Academic, Work/Cold Email, Social/Microblog, Forum/Community, Technical Docs/README, Blog/Essay, Marketing/UX Copy) while matching the author's voice.

## Repository Structure

```text
anti-ai-slop-writing/
├── skills/anti-ai-slop-writing/
│   ├── SKILL.md                             # Global 5-phase workflow & routing
│   └── references/
│       ├── structural-tells.md              # 12 universal rhetorical & formatting tells
│       ├── lexical-and-multilingual.md      # Translationese, puffery, voice, when not to act
│       └── genre-registers.md               # 7 venue registers & cross-lingual typography
├── adapters/
│   ├── cursor/anti-ai-slop-writing.mdc      # Cursor rule adapter
│   └── copilot/copilot-instructions.md      # GitHub Copilot adapter
├── AGENTS.md                                # OpenCode / Codex / Antigravity root pointer
├── install.sh                               # macOS / Linux installer
└── install.ps1                              # Windows PowerShell installer
```

## Installation

### macOS / Linux

```bash
git clone https://github.com/jobjab-dev/anti-ai-slop-writing.git
cd anti-ai-slop-writing
chmod +x install.sh

# Interactive selector or flags:
./install.sh --claude        # Global (~/.claude/skills)
./install.sh --antigravity   # Global (~/.gemini/antigravity/skills)
./install.sh --cursor        # Current project (.cursor/)
./install.sh --all           # Install for all supported tools
```

### Windows (PowerShell)

```powershell
git clone https://github.com/jobjab-dev/anti-ai-slop-writing.git
cd anti-ai-slop-writing

.\install.ps1 --claude
.\install.ps1 --antigravity
.\install.ps1 --cursor
.\install.ps1 --all
```

Run `./install.sh --help` or `.\install.ps1 --help` for custom `--target <dir>` and adapter options (`--codex`, `--opencode`, `--windsurf`, `--copilot`, `--agents`).

## Usage

Once installed, ask your agent to write or edit prose with the skill active:

```text
De-slop this LinkedIn post using anti-ai-slop-writing.
```

```text
Review this Japanese product announcement with anti-ai-slop-writing and keep our casual developer blog tone.
```

## Non-Goals

- Does not invent missing data, quotes, or case studies—inserts `[ADD: ...]` tags instead.
- Does not rewrite code blocks, legal boilerplate, verbatim quotes, or single-line fixes beyond what you asked to change.
