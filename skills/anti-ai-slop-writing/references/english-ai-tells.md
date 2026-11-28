# English AI-Slop Tells & Rewrite Rules

Distilled from `humanizer` and `deslopify` for articles, posts, newsletters, and emails.

## 1. Three-Way Triage for `"Not X, But Y"` (`deslopify`)

Every negative parallelism gets one of these exact treatments:

1. **Strawman negation** (nobody actually claims X) -> Delete X and state Y with concrete evidence.
   - *Bad:* `"It's not just a database; it's a paradigm shift for engineering velocity."`
   - *Good:* `"Queries that took 400ms on Postgres finished in 18ms after moving hot counters to Redis."`
2. **Real contrast** (readers genuinely hold X) -> Name who holds X and state specifically why Y beats it.
   - *Bad:* `"It's not about writing more tests; it's about writing smarter tests."`
   - *Good:* `"Teams often chase 100% line coverage, but five stateful invariant tests catch more balance bugs than fifty unit mocks."`
3. **Empty claim** -> Delete the whole sentence.

**Banned escape hatches** (never replace `"not X, but Y"` with these):
- `"less about X than Y"`
- `"X matters, but Y matters more"`
- `"the real X is Y"` / `"the question isn't X, it's Y"`
- `"X? Y."` (rhetorical-question variant)
- `"— not X, but Y"` (em-dash contrast form)

## 2. Banned Puffery, False Ranges & Hedging (`humanizer` + `deslopify`)

| Category | Flagged Tells | Rewrite Rule & Concrete Example |
|---|---|---|
| **Puffery words** | `delve`, `pivotal`, `crucial`, `seismic`, `testament`, `tapestry`, `landscape` (abstract), `intricate`, `meticulous`, `vibrant`, `enduring`, `underscore` (verb), `quietly`, `align with`, `bolstered`, `garner`, `interplay` | Swap for plain words or concrete facts. *"Plays a pivotal role in"* -> *"controls"* or *"runs"*. |
| **Weak verb bloat** | `serves as`, `stands as`, `functions as`, `boasts`, `features`, `offers` | Use **`is`**, **`are`**, or **`has`**. *"The tool boasts 12 plugins"* -> *"The tool has 12 plugins"*. |
| **Shallow `-ing` tails** | `..., highlighting / underscoring / ensuring / reflecting / fostering / showcasing...` | Drop the participial tail or split into a separate concrete fact. |
| **Rule-of-three** | `fast, reliable, and scalable`; 3 parallel examples in a row | Keep the single strongest item, or break symmetry when all 3 carry distinct facts. |
| **False ranges** | `from startups to Fortune 500s`; `from ideation to deployment` | Name the exact two things or cut the fake span. *"Works for 5-person teams and 200-seat orgs."* |
| **Hedged both-sidesing** | `it's worth noting`, `while X, it's also true that Y`, `arguably`, `might potentially` | Commit to one clear stance. Keep a counterpoint only when the author explicitly concedes it. |
| **Borrowed authority** | `experts argue`, `studies show`, `industry reports`, `observers note` | Name the real source + year, or cut the claim (`[ADD: cite study]`). |

## 3. Cadence, Em-Dash Budget & Stock Skeletons

- **Uniform cadence**: Break any run of 3+ consecutive sentences within +/-4 words of the same length or sharing identical `Subject + Verb + Elaboration` syntax. Mix short direct statements with longer explanatory sentences—without falling into a robotic long-short-long metronome.
- **Em-dash budget**: At most **1 em dash (`—`) per ~150 words**, zero in `"— not X, but Y"`, and never two em dashes in one sentence. Use periods, commas, or parentheses instead.
- **Stock skeletons (cut outright)**:
  - *Openers:* `"In today's fast-paced world..."`, `"Let's dive in"`, `"Here's what you need to know"`, `"Honestly?"` -> Start directly on the point.
  - *Closers:* `"That distinction matters."`, `"Read that again."`, `"In conclusion..."`, `"Ultimately..."`, `"The future looks bright."`, `"What do you think?"` -> Stop when the last fact is stated.

```text
// BEFORE (AI paragraph: strawman contrast + puffery + triad + closer + bait)
In today's fast-paced tech landscape, shipping code isn't just about speed — it's about trust. It's pivotal to remember that seamless workflows empower teams, ensuring resilience, clarity, and velocity. Furthermore, it's worth noting that small startups and global enterprises alike benefit from this approach. That distinction matters. What do you think?

// AFTER (Concrete, human, varied cadence)
Shipping fast breaks trust when users hit silent payment failures. Automated webhook retries and clear error messages cut our support tickets by 40% last quarter. Both our two-person API team and larger merchant accounts stopped needing manual invoice resets.
```

## 4. Overcorrection Traps

- **No fake typos or forced slang**: Never replace AI stiffness with manufactured `"ngl"`, `"lowkey"`, or sloppy grammar.
- **Keep precision in technical/academic prose**: Cutting slop there means removing puffery and committing to evidence, not adding casual attitude.
