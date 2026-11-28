---
name: anti-ai-slop-writing
description: Strip AI-generated writing tells (negative parallelism, em-dash overuse, forced triads, puffery vocabulary, translationese, uniform sentence cadence, and hedged both-sidesing) from prose in any language while preserving authorial voice and facts. Use whenever writing, editing, or reviewing articles, social posts, emails, docs, or agent-drafted replies.
version: "1.1.0"
---

# Anti-AI-Slop Writing

You cannot reliably spot AI tells in your own freshly generated draft, and rewriting a sentence often reintroduces a new tell. Treat de-slopping as a mechanical audit followed by meaning-first rewriting and a fresh-eyes verification loop.

Write these rules to apply to **any language** the user writes in. Never apply English punctuation, syntax, or idiomatic norms blindly onto another language; always restore the native register of the target language.

## Core Principles

1. **Detect mechanically, rewrite by meaning.** Never swap banned words for synonyms inside the same sentence skeleton; extract the concrete claim, event, or number and rebuild the sentence from scratch.
2. **Never invent facts.** If a sentence has zero concrete facts left after stripping fluff, insert `[ADD: specific detail needed]` and tell the user what input is missing. Never fabricate metrics, quotes, citations, or stories.
3. **Preserve author voice over neutrality.** If the user supplies a sample, notes, or rough draft, keep their slang, sentence length, punctuation habits, spelling quirks, and edge. Never "clean up" human personality into corporate blandness.
4. **Separate structural, lexical, and register fixes.** Structure shapes how claims connect; lexis covers inflated phrasing and translationese; register calibrates tone to the venue and language.
5. **Know when not to act.** Stop rewriting if the text is already clean, or if the user asks for an exact copy edit of one line only, verbatim quotes, legal boilerplate, code snippets, or strict formatting templates.

## Reference Routing

Load only the reference file(s) needed for the current task before editing or reviewing prose:

| Situation / Focus | Reference File |
|---|---|
| Rhetorical skeletons, symmetry, triads, dashes, cadence, openers, closers, agent residue | [references/structural-tells.md](references/structural-tells.md) |
| Puffery vocabulary, cross-lingual translationese, honorific/loanword bloat, voice matching, when not to act | [references/lexical-and-multilingual.md](references/lexical-and-multilingual.md) |
| Target venue calibration (Academic, Email, Social/Microblog, Forum/Community, Docs, Blog/Essay, Marketing) | [references/genre-registers.md](references/genre-registers.md) |

## Five-Phase Workflow

Execute these phases in order whenever drafting or de-slopping prose in any language:

### Phase 1: Fix the Target
Identify before touching a word:
- **Language & Script:** Which language (and dialect/script) is the final text in?
- **Venue & Audience:** Blog, email, social post, forum reply, academic paper, technical docs, or marketing page?
- **Voice Anchor:** Match the user's rough draft or sample if provided; otherwise match a plainspoken human expert in that language and venue.
- **Edit Scope:** Full rewrite, surgical tightening, or single-line fix? Do not touch parts outside the requested scope.

### Phase 2: Mechanical & Structural Scan
Inspect every paragraph against these quantitative and structural checks before rewriting:
- **Negative parallelism (`not X, but Y` and equivalents in any language):** Flag all `not X, but Y` / `it's not about X; it's about Y` / `not just X — it's Y` / `rather than X, it is Y` constructions. Zero tolerance unless defending an earned, factual distinction.
- **Em-dash / parenthetical dash budget:** Count dashes (`—`, `–`, `--`, spaced hyphens). Allow at most **1 per ~150 words**; zero in casual replies, texts, or languages where em-dashes look translated.
- **Triads & symmetric lists:** Flag every three-part list (`A, B, and C`), parallel `no X, no Y, no Z` chains, and stacked adjective/verb pairs (`fast, reliable, and scalable`).
- **Sentence cadence variance:** Check word/clause length across consecutive sentences. If 3 or more adjacent sentences share nearly identical length (±4 words in English, or near-equal clause counts in character/analytic languages) or repeat the same syntactic opener, break the rhythm.
- **Formatting tells:** Flag decorative bold lead-ins on bullet lists (`**Speed:** ...` / full-width `**項目：** ...`), arrow bullets (`->` / `→`) in prose, decorative emojis, curly smart quotes pasted into plain editors, and headings immediately repeated in the first sentence.
- **Lexical & translationese scan:** Flag stock AI hype words, avoided simple copulas (`serves as` instead of `is`), vague attributions (`researchers say`), `-ing` participial tack-ons, and literal foreign calques (loaded from [references/lexical-and-multilingual.md](references/lexical-and-multilingual.md)).

### Phase 3: Rewrite by Meaning
Rebuild flagged passages directly from what the author actually meant:
1. Ask: *What concrete claim, action, observation, or trade-off is happening here?*
2. State that point in plain native syntax without decorative symmetry.
3. Keep at least one specific anchor per key claim (tool name, number, timeframe, failure mode, constraint, or named person). If missing, insert `[ADD: ...]`.
4. **Overcorrection guardrails (do not replace one AI tell with another):**
   - Replacing every `—` with `;` turns AI punctuation into stiff academic punctuation. Use periods, commas, parentheses, or restructured clauses instead.
   - Chasing cadence variance by artificially alternating micro-sentences and run-ons reads manic. Vary sentence length naturally by joining related ideas and cutting filler.
   - Stripping `not X, but Y` by swapping `not only X, but also Y` is still negative parallelism. State the positive claim directly.

### Phase 4: Fresh-Eyes Verification Loop (Max 4 Passes)
Re-read the entire rewritten text from top to bottom looking specifically for tells introduced during Phase 3:
- Did rewriting create a new punchy one-line closer at the end of a paragraph or at the end of the piece?
- Did fixing a triad create an awkward two-item paired slogan (`clear and actionable`, `fast yet thoughtful`)?
- Are paragraphs still uniformly 3–4 sentences long?
- Did an escape hatch slip in (`more than just`, `beyond simple`, `at its core`, `fundamentally`)?

If any tell remains, fix it and run another pass. **Stop after 4 passes**—diminishing returns after pass 4 risk flattening human voice.

### Phase 5: Venue & Native-Language Register Check
Read the final draft aloud (mentally or literally) in the target language and check against [references/genre-registers.md](references/genre-registers.md):
- Does this sound like a real native practitioner writing in this specific venue, or like translated/polished LLM output?
- Are greeting, closing, formality level, contractions, and punctuation idiomatic for that culture and platform?
- Are all numbers, quotes, links, and facts identical to the source inputs (zero hallucinations, zero hidden uncertainty)?
