# Universal Structural AI Tells

AI models across languages default to symmetrical, theatrical sentence skeletons. These patterns trigger reader skepticism even when individual words look normal.

## 1. Negative Parallelism (`not X, but Y`) & Escape Hatches
Denying an unasked premise to make the real point sound deep. Common forms across languages:
- `not X, but Y` / `not just X, it's Y` / `less about X, more about Y`
- `rather than X, it is Y` / `far from X, it's Y`
- `isn't a X — it's a Y` / `wasn't simply X; it became Y`

**Known escape hatches (models use these when told to avoid `not X, but Y`):**
- `more than X` / `beyond X` / `goes beyond mere X`
- `at its core` / `fundamentally` / `ultimately` / `in essence`
- `the real shift is...` / `what actually matters is...`

**Three-Way Triage:**
1. **Fake contrast (delete X completely):** If nobody seriously holds X, drop X and state Y plainly.
2. **Real but dramatic contrast (state as plain trade-off):** Replace the rhetorical antithesis with `causes`, `costs`, `replaces`, or two plain clauses.
3. **Genuine factual correction (keep only if earned):** Keep negative framing only when directly rebutting an explicit misconception named in the text.

*Before:* "Good observability isn't about collecting more logs; it's about asking sharper questions when things break."
*After:* "Collecting more logs wastes storage unless your queries isolate why a request failed."

## 2. Punchy One-Line Closers & Fragments
Ending paragraphs, sections, or whole pieces with a dramatic short sentence or isolated fragment meant to feel like a mic-drop.
- Patterns: `And that changes everything.` / `Full stop.` / `Nothing less.` / `Quietly.` / `Every single time.`
- Fix: Either cut the closer (the preceding concrete sentence already landed the point) or fold the real takeaway into the paragraph body.

*Before:* "Three teams migrated to the new queue last quarter, cutting p99 latency by 40ms. That's the difference."
*After:* "Three teams migrated to the new queue last quarter and cut p99 latency by 40ms."

## 3. Staged Run-Ups & Throat-Clearing Openers
Starting a draft with sweeping historical, global, or philosophical wind-up before reaching the topic.
- Patterns: `In today's fast-paced digital world...`, `Since the dawn of...`, `Let's be honest:`, `Here's the thing nobody talks about:`, `Look, ...`
- Fix: Delete the opening paragraph or sentence and start at the first concrete sentence.

*Before:* "In an era where distributed systems define modern software, reliability has never been more critical. When our payment webhook dropped 2% of events on Tuesday..."
*After:* "On Tuesday, our payment webhook dropped 2% of events because the retry worker deadlocked."

## 4. Arguing With No One (Strawman Setup)
Inventing vague critics (`many people think`, `most teams assume`, `critics often claim`, `you might be tempted to believe`) solely to knock them down.
- Fix: Cut the imaginary opponent unless citing a real, named person, benchmark, or documented practice.

## 5. Forced Triads & Symmetric Parallelism
Grouping ideas into neat threes (`fast, flexible, and future-proof`; `no hype, no fluff, no shortcuts`) or repeating identical clause shapes (`Whether you're X, Y, or Z`).
- Fix: Use the actual count of items that exist (1, 2, 4, or 5). Break parallel adjective triplets by keeping the 1 specific trait with evidence and deleting the filler siblings.

*Before:* "The CLI is lightweight, intuitive, and extensible—built for beginners, teams, and enterprises alike."
*After:* "The CLI ships as a single 14 MB static binary with plugin hooks for custom linters."

## 6. Uniform Sentence Cadence & Monotony
LLMs default to medium-length declarative sentences of 12–18 words, stacked in 3-sentence paragraphs of near-identical structure.
- **Detection rule:** Scan consecutive sentences. Flag any streak of 3+ sentences within ±4 words of each other, or 3+ consecutive sentences opening with the same part of speech (`The...`, `This...`, `It...`, or repeated subject-verb openings).
- **Fix:** Mix natural lengths—let complex causal explanations run longer, let direct answers sit in 5–7 words, and vary paragraph lengths (some 1–2 sentences, some 4–6 sentences).

## 7. Em-Dash & Parenthetical Overuse
Using `—` mid-sentence as a dramatic pause, list delimiter, or punchline setup multiple times per page.
- **Budget:** Maximum **1 em-dash per ~150 words** (0 in casual chat/SMS/social replies, and 0 in languages whose native typography avoids em-dashes).
- **Fix:** Replace extra dashes with periods, commas, parentheses, or rewritten clauses—never mass-replace them with semicolons.

## 8. Stacked Qualifiers & Noun-Chain Adjectives
Piling multiple adjectives, adverbs, or hyphenated modifiers onto one noun (`quietly-transformative, deeply-human, battle-tested architecture`).
- Also flag hyphenated modifier pairs placed right after nouns (`clean, production-ready—and surprisingly fast`).
- Fix: Keep the single concrete modifier backed by facts; delete the rest.

## 9. Shallow `-ing` Participial Clauses & Passive Evasion
Tacking `..., highlighting...`, `..., underscoring...`, `..., paving the way for...`, `..., ensuring that...` onto the end of sentences to feign deeper analysis without stating causation.
- Also flag agentless passives (`Mistakes were made`, `It was decided`) that hide who acted.
- Fix: State who did what and what concretely happened next.

*Before:* "The team shipped the cache patch on Friday, highlighting their commitment to performance and ensuring smoother onboarding."
*After:* "The team shipped the cache patch on Friday, which cut cold-start API responses from 800ms to 190ms."

## 10. Formatting Tells & Decorative Scaffolding
- **Bold lead-in lists (`**Item:** Explanation...` or full-width `**Item：** ...`):** Default LLM list template across Latin and CJK scripts. Use plain bullets, numbered steps when sequence matters, or merge 2–3 short points into prose.
- **Arrow bullets (`->` / `→` in narrative prose):** Keep arrows for diagrams and state transitions, not prose lists.
- **Decorative heading repeats:** Rewriting the heading verbatim in the first sentence right below it. Let the first sentence advance the thought instead of summarizing the heading.
- **Curly/smart quotes (`“ ”`, `‘ ’`) & invisible markers:** Convert to straight quotes in code, CLI docs, and plain text unless publishing typographically typeset copy.

## 11. Hedged Both-Sidesing & Empty Synthesis
Wrapping up a topic with non-committal symmetry (`While X offers clear benefits, Y presents notable challenges; ultimately, balance is key`) or empty signposting (`This brings us to an important question:`).
- Fix: Take the actual position supported by the evidence, state the specific condition under which X beats Y, or end when the evidence ends.

## 12. Chatbot Residue & Self-Referential Prose
- **Chatbot openers/closers:** `Great question!`, `Certainly! Here is...`, `I hope this helps! Let me know if you'd like me to refine this further.` Strip completely from documents and handoffs.
- **Writing about the document instead of the subject:** `This section explores...`, `Below, we will examine...`, `This document outlines...` Start directly with the subject itself.
- **Re-explaining shared context:** Restating background the user already knows in replies. Answer the new question directly.
- **Silent guesses & hedging disclaimers:** If a detail isn't verified, mark `[VERIFY: ...]` or ask instead of guessing plausibly.
