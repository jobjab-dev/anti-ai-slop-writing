# AGENTS.md — Anti-AI-Slop Writing (EN + TH)

Strip AI-generated writing fingerprints from English and Thai prose (articles, X, Reddit, LinkedIn, Facebook, emails, newsletters) while preserving facts and voice.

## Core Rules

1. **Fix Target First**: Confirm venue, audience, and core claim before rewriting.
2. **Rewrite by Meaning + Re-Scan Loop**: Do not swap `"not X, but Y"` for `"less about X than Y"`. State the assertion directly and re-scan your rewrite (up to 4 passes) until pattern hits reach zero.
3. **Preserve Truth & Avoid Overcorrection**: Never invent stats or citations (`[ADD: detail]` when missing). Never inject fake typos or forced slang.
4. **Cut EN & TH AI Tells**: Remove puffery (`pivotal`, `delve`, `tapestry`, `ยกระดับ`, `ปลดล็อกศักยภาพ`, `ไร้รอยต่อ`), Thai negative parallelisms (`ไม่เพียงแต่...แต่ยัง...`), stock openers/closers (`In today's fast-paced world`, `ในยุคดิจิทัล`, `กล่าวโดยสรุปคือ`), em-dash chains (`<= 1` per ~150 words), and uniform sentence cadence.
5. **Match Venue Register**: Tailor formatting and tone to X, Reddit, LinkedIn, Facebook, Email, or Blog/Technical venues.

## Progressive Disclosure Routing

When `skills/anti-ai-slop-writing/` is present, load ONLY the needed reference:
- `skills/anti-ai-slop-writing/SKILL.md` — Core workflow loop, rules, and checklist.
- `skills/anti-ai-slop-writing/references/english-ai-tells.md` — `"not X, but Y"` 3-way triage, puffery, cadence, em-dash rules.
- `skills/anti-ai-slop-writing/references/thai-ai-tells.md` — Thai negative parallelisms, buzzwords, translationese, tone.
- `skills/anti-ai-slop-writing/references/genre-registers.md` — X, Reddit, LinkedIn, Facebook, Email, Blog/Technical profiles.
