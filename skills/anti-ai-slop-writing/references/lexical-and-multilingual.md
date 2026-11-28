# Universal Lexical Tells, Translationese & Voice Rules

Vocabulary slop works differently across languages, but its root mechanisms are universal: inflated register, literal cross-lingual calques from English, vague authority claims, and flattening human quirks.

## 1. Cross-Lingual Translationese (Universal Rule)
When LLMs write in any non-English language, they frequently think in English sentence skeletons and translate word-for-word, producing unnatural prose even with zero grammatical errors:
- **Subject/passive overuse in pro-drop or topic-prominent languages:** Dropping natural zero-pronouns or topic markers to force an explicit `It / This / One` subject in every sentence, or translating English agentless passives literally (`was conducted by`, `is being driven by`) where native speakers use active or impersonal constructions.
- **Calqued English discourse markers:** Translating `At the end of the day`, `In today's landscape`, `It's worth noting that`, `First and foremost`, or `Crucially,` word-for-word instead of using native transitions (or deleting the filler altogether).
- **Abstract nominalization chains:** Turning direct native verbs (`we measured`, `users leave`, `costs rose`) into stiff noun phrases (`the conduction of measurement`, `user attrition acceleration`, `cost escalation`). Restore concrete verbs.
- **Unnecessary loanword / mixed-script bloat:** Dropping untranslated English corporate buzzwords (`leverage`, `synergy`, `mindset`, `seamless`, `scalable`) into another language when concise native words already carry sharper meaning. Keep technical terms in English only when practitioners in that domain genuinely use them (`webhook`, `latency`, `CI/CD`).
- **Over-formal honorifics & textbook stiffness:** Defaulting to hyper-polite, legalistic, or broadcast-news pronouns, particles, and endings in casual blogs, chats, or developer docs. Match the actual social distance of the venue.

## 2. Universal Lexical Inflation Categories
Instead of hunting only one word list, flag any word or phrase fitting these four mechanisms in **any language**:

### A. Puffery & False Grandeur
Words that inflate ordinary software, business, or everyday actions into historic turning points.
- *Signals:* Claims that a routine change is `revolutionary`, `landmark`, `transformative`, `pivotal`, `vital`, or `enduring`.
- *Fix:* Name what changed, by how much, and for whom.

### B. Avoided Simple Copulas & Weak Verb Substitution
Replacing `is`, `are`, `has`, `uses`, or `causes` with pompous stand-ins (`serves as`, `stands as`, `boasts`, `features`, `represents a cornerstone of`, `plays a vital role in`, `acts as a testament to`).
- *Fix:* Use the simplest direct verb (`is`, `has`, `runs`, `blocks`, `cuts`).

### C. Vague Attribution & Borrowed Authority
Hiding behind unnamed crowds to make assertions sound peer-reviewed (`experts say`, `industry leaders recognize`, `studies show`, `observers note`, `many developers agree`).
- *Fix:* Cite the specific study, person, repo, benchmark, or date—or state it plainly as your own observation.

### D. Artificial Enthusiasm & Sales Gloss
Injecting breathless adjectives where neutral facts belong (`seamless`, `effortless`, `game-changing`, `cutting-edge`, `unleash`, `elevate`, `supercharge`, `bespoke`, `holistic`).
- *Fix:* Delete the adjective and describe the concrete mechanism or user-visible result.

## 3. High-Frequency English Benchmark Watchlist
Use this reference table when auditing English text—and treat each item as a diagnostic trigger to look for its direct equivalents in any other language:

| Category | Watchlist Terms (English Benchmark) | Plain Replacement Principle |
|---|---|---|
| Inflated Verbs | `delve`, `leverage`, `utilize`, `foster`, `garner`, `underscore`, `showcase`, `spearhead`, `bolster`, `elevate`, `unleash`, `navigate`, `harness`, `streamline`, `empower`, `revolutionize`, `reimagine`, `illuminate`, `unravel`, `catalyze` | Use direct verbs: `check`, `use`, `help`, `show`, `lead`, `cut`, `build`, `explain` |
| Inflated Nouns | `tapestry`, `landscape`, `testament`, `cornerstone`, `linchpin`, `beacon`, `catalyst`, `paradigm`, `synergy`, `ecosystem`, `framework` (when vague), `interplay`, `journey`, `nuance`, `realm` | Name the actual object: `market`, `system`, `codebase`, `evidence`, `pattern`, `trade-off` |
| Inflated Adjectives | `pivotal`, `crucial`, `vital`, `seamless`, `robust`, `vibrant`, `intricate`, `meticulous`, `groundbreaking`, `transformative`, `holistic`, `enduring`, `bespoke`, `cutting-edge`, `ever-evolving`, `deeply`, `quietly`, `stark` | Quantify or describe behavior: `handles 5k req/s`, `rarely crashes`, `takes 2 steps` |
| Empty Transitions | `Moreover`, `Furthermore`, `Additionally`, `Crucially`, `Notably`, `Importantly`, `Ultimately`, `Fundamentally`, `In today's...`, `When it comes to...`, `It is worth noting that` | Cut completely, or connect logically with `so`, `but`, `because`, or nothing |
| Copula Dodges | `serves as`, `stands as`, `acts as`, `boasts`, `features`, `marks a significant shift` | `is`, `has`, `changed` |

*Context check:* Technical nouns like `ecosystem` (in biology or package registries), `robust` (in statistics), or `landscape` (in literal geography/photography) are valid when used literally. Flag them only when used as abstract filler.

## 4. Vague Specifiers & Missing Proof (`[ADD: ...]`)
If stripping AI fluff leaves a bare platitude (`"Our new workflow improves team productivity dramatically"`), do **not** invent numbers (`"by 42%"`) or fake anecdotes (`"Last week, Sarah from Ops..."`). Replace the unsupported claim with an explicit placeholder:
- `Our new workflow cuts [ADD: specific step/time] from [ADD: baseline] to [ADD: new metric].`
- Always list unresolved `[ADD: ...]` tags concisely for the author at the end of your reply.

## 5. Voice Preservation & Sample Matching
Never erase a human writer's voice in the name of cleanliness:
- **Match existing texture:** If the draft uses short fragments intentionally, mild profanity, parentheses, colloquialisms, British or regional spelling, or idiosyncratic punctuation, keep them.
- **Single-feature tell vs cluster rule:** One isolated instance of `crucial` or one em-dash in a 600-word essay does not prove AI slop. Intervene aggressively when tells cluster (3+ distinct signals in a short span) or flatten meaning.
- **Concrete > smooth:** An imperfect, slightly bumpy sentence with a real failure story always beats a grammatically polished truism.

## 6. When NOT to Act
Leave text untouched (or ask before rewriting) when:
1. The user asks for a **single-line edit** or typo fix—never expand scope into a full rewrite.
2. The text is a **verbatim quote**, legal clause, regulatory notice, or compliance boilerplate.
3. The passage is a **code block, CLI command, API schema, or structured template** where wording is fixed.
4. The draft already passes the structural, lexical, and register checks—avoid busywork edits just to show changes.
