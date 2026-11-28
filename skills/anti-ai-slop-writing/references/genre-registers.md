# Genre & Venue Registers (Global)

De-slopped prose fails if it lands in the wrong register. Removing AI tells is not enough—calibrate tone, structure, length, and formatting to the exact venue and native conventions of the target language.

| Venue | Target Voice & Cadence | Hard Rules |
|---|---|---|
| **Academic / Research Paper** | Disinterested, precise, scoped claims tied to method and citation | No marketing hype (`groundbreaking`, `unprecedented`), no dramatic fragments, no throat-clearing intros. State limits and negative results plainly. Preserve domain terminology accurately. |
| **Work / Cold Email** | Busy human colleague or direct peer; scannable in 10 seconds | Ask or inform in the first 2 lines. Zero `I hope this email finds you well`, zero fake `Re:` prefixes, zero multi-clause polite padding. One clear ask or next step. |
| **Social / Microblog (X, LinkedIn, Threads)** | Sharp observation, earned story, or concrete artifact; conversational rhythm | Cut broetry (single-line dramatic stair-stepping), cut `not X, but Y` hooks, cut forced 3-item lessons, cut engagement-bait closers (`Agree? Thoughts?`), and cut hashtag spam. |
| **Forum / Community (Reddit, HN, Discord, Pantip, local dev groups)** | Native participant sharing what happened, what broke, or what worked | Zero marketer voice, zero exclamation-point cheerleading, zero textbook honorifics in casual threads. Give real steps, constraints, trade-offs, and honest caveats. |
| **Technical Docs / README / Release Notes** | Plainspoken operator manual; assumes an intelligent, hurried reader | Lead with what the tool does and its non-goals. No superlatives (`blazingly fast`), no decorative emojis on headings, no `**Benefit:** explanation` walls where a command or table works better. |
| **Blog / Long-Form Essay** | Specific point of view anchored in concrete scenes, trade-offs, and artifacts | Earn transitions through logic, not `Moreover/Furthermore`. Mix paragraph lengths naturally. End when the argument finishes—never tack on an inspirational summary paragraph. |
| **Marketing / Landing Page / UX Copy** | Clear promise + proof + mechanism in the customer's own words | Lead with what the product does and for whom. Ban unverified percentages, generic `Why choose us?` triads, and contrast taglines (`Not just a tool—a movement`). State concrete limits alongside benefits. |

## Cross-Language Venue Calibration Notes

1. **Greeting & Politeness Calibration:**
   - Do not import English casualness (`Hey team!`) into languages/cultures where first-contact business mail expects a standard greeting, and do not import formal officialese into casual developer chats.
   - Use the pronoun, particle, and sentence-ending register that native practitioners actually type in that exact venue.
2. **Code-Switching & Technical Terms:**
   - In non-English tech blogs, forums, and docs, keep established technical identifiers (`PR`, `Docker`, `state`, `latency`) in English if native engineers say them that way—only strip translated English idioms and corporate fluff.
3. **Typography Follows Target Language:**
   - Respect native spacing, quotation, and punctuation norms (e.g., CJK full-width punctuation vs Latin spacing, French guillemets/spacing if typeset, Thai minimal punctuation without random em-dashes). Never force English dash-heavy cadence into another script.
4. **Short-Form Restraint:**
   - In chat, PR comments, commit messages, and issue replies, brevity beats polish. A 1-sentence factual reply with a file path or log line is better than a 3-paragraph structured explanation.
