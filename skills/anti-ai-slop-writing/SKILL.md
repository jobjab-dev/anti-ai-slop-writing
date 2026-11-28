---
name: anti-ai-slop-writing
description: Use when writing, editing, or de-slopping prose in English or Thai—including articles, social posts (X, Reddit, LinkedIn, Facebook), emails, newsletters, or announcements—to eliminate "not X, but Y" phrasing, puffery, em-dash chains, uniform cadence, Thai translationese, and stock AI skeletons.
license: MIT
metadata:
  version: "1.0.0"
---

# Anti-AI-Slop Writing (EN + TH)

Strip AI-generated sentence habits from prose without inventing facts or flattening the writer's voice.

## Core Rules

1. **Fix Target First**: Identify the venue/genre, audience, and core claim before rewriting. Slop hides missing claims.
2. **Mechanical Scan + Rewrite by Meaning**: Never fix a pattern by swapping it for a synonym (`"it's not X, it's Y"` -> `"it's less about X than Y"` is still slop). State the concrete assertion directly.
3. **Re-Scan Loop (Max 4 Passes)**: Rewrites reintroduce AI habits. Re-scan your draft after rewriting until pattern hits drop to zero and sentence lengths vary naturally.
4. **Preserve Truth & Never Invent**: Keep exact facts, numbers, dates, names, and claims. If an example needs a real detail you lack, insert `[ADD: specific detail]` instead of guessing.
5. **Avoid Overcorrection**: Do not inject fake typos, forced slang, or fake attitude. Keep precision in technical and academic writing.

## Routing Rule (Progressive Disclosure)

Load **ONLY** the reference file(s) needed for the active task:

| Writing Task | Load File |
|---|---|
| English prose, `"not X, but Y"` triage, puffery/buzzwords, cadence, em-dash rules | `references/english-ai-tells.md` |
| Thai or bilingual EN/TH prose (`ไม่เพียงแต่...แต่ยัง...`, Thai buzzwords, translationese) | `references/thai-ai-tells.md` |
| Venue calibration (X/Twitter, Reddit, LinkedIn, Facebook, Email, Blog, Technical/Academic) | `references/genre-registers.md` |

## De-Slop Audit Checklist

Verify before returning any rewritten or newly drafted prose:

- Zero `"not X, but Y"` / `"ไม่เพียงแต่...แต่ยัง..."` negative parallelisms and zero banned escape hatches.
- Zero puffery/buzzwords (`pivotal`, `delve`, `tapestry`, `ยกระดับ`, `ปลดล็อกศักยภาพ`, `ไร้รอยต่อ`).
- Em-dash budget respected (`<= 1` per ~150 words; zero `— not X, but Y` contrast dashes).
- Cadence varied naturally (no 3+ consecutive sentences of identical length/structure).
- Zero stock openers/closers (`In today's fast-paced world`, `ในยุคดิจิทัล`, `กล่าวโดยสรุปคือ`, `What do you think?`).
- Matches target venue format (e.g., no bold bullet essays on Reddit; no broetry spacing on LinkedIn).
