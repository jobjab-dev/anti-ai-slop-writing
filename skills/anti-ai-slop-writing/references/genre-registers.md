# Genre & Venue Register Guide (`deslopify`)

Prose that works in a technical blog fails immediately on Reddit or X. Always verify the target venue before returning the final draft.

## 1. X (Twitter)

- **Format**: 1–3 tight sentences with one concrete observation, result, or link. Zero hashtag salad (`#AI #Web3 #Tech`), zero `"Thread 🧵👇"` hype unless sharing a real multi-step breakdown, zero engagement-bait endings (`"Agree?"`).
- *Bad:* `"🚀 Just shipped something game-changing! It's not just a checklist — it's an entire paradigm shift for devs! Drop a 🔥 below! #OpenSource #AI"`
- *Good:* `"Open-sourced a Supabase Auth skill for Next.js (@supabase/ssr, Turnstile, E.164 OTP, and aal2 RLS enforcement). Feedback welcome: https://github.com/..."`

## 2. Reddit (`r/webdev`, `r/ClaudeAI`, Technical Subreddits)

- **Format**: Conversational plain paragraphs, honest trade-offs/limitations upfront, zero marketing pitch, **zero bold-label bullet essays** (`- **Feature:** Description`), zero emoji headers.
- *Bad:* `"Hey folks! Let's dive into how our seamless, cutting-edge toolkit elevates your workflow:\n- 🚀 **Blazing Speed:** ..."`
- *Good:* `"I kept hitting the same three bugs when letting coding agents wire up Supabase Auth (getSession() on the server, unvalidated next redirects, and UI-only MFA). So I bundled the checks into a small skill repo. Note that it targets @supabase/ssr on web apps only; mobile adapters aren't in there yet."`

## 3. LinkedIn

- **Format**: Normal multi-sentence paragraphs. Refuse single-line "broetry" (one sentence per line with blank gaps), fabricated leadership stories (`"Yesterday, my Uber driver taught me about B2B SaaS..."`), and forced moral takeaways.
- *Bad:* `"Most teams fail at security.\n\nNot because they lack tools.\n\nBecause they lack mindset.\n\nRead that again."`
- *Good:* `"Two patterns caused most of the auth bugs we caught before launch this quarter: checking getSession() instead of getUser() in Next.js middleware, and forgetting aal2 RLS policies on sensitive tables. Fixing both took under an hour once we added a pre-deploy checklist."`

## 4. Facebook Dev / Creator Groups (EN & TH)

- **Format**: Peer-to-peer tone, state what you built or found in sentence 1, include real limitations so readers trust it, keep emojis to 0–1.
- *Bad (TH):* `"🚀 แจกเครื่องมือสุดปังที่จะมายกระดับการทำงานของทุกคน! ไม่เพียงแต่ช่วยประหยัดเวลา แต่ยังเปลี่ยนโลกการเขียนโค้ดของคุณไปตลอดกาล! 💡"`
- *Good (TH):* `"ทำ Skill ตัวใหม่ไว้ช่วยตรวจโค้ด Supabase Auth ก่อนขึ้น prod ครับ หลักๆ จะดักเรื่องใช้ getSession() ผิดฝั่ง, กัน open redirect ตรง callback, กับบังคับ aal2 ใน RLS ตอนนี้รองรับเฉพาะสาย Web (@supabase/ssr) นะครับ ลองเอาไปปรับใช้หรือติชมได้เลย"`

## 5. Email (Outreach, Support & Updates)

- **Format**: Put the ask or decision in the **first sentence**. Cut `"I hope this email finds you well"`, `"I wanted to reach out regarding..."`, and bloated sign-offs. Keep subject lines literal.
- *Bad:* `"Subject: Exciting Partnership Opportunity! Hope this email finds you well! In today's evolving landscape..."`
- *Good:* `"Subject: Fix for webhook timeout on /api/invoices\n\nHi Alex — your invoice webhook timed out after 5s on two test runs today because our IP isn't allowlisted yet. Can you add 203.0.113.10 or check the 403 logs?"`

## 6. Long-Form Blog, Technical & Academic Prose

- **Blog**: Vary paragraph length naturally and end on the last concrete finding or next step—cut `"In conclusion"` recap paragraphs.
- *Bad:* `"In conclusion, choosing the right caching layer is pivotal in today's landscape. Exciting improvements await teams that embrace this journey."`
- *Good:* `"Moving session counters to Redis cut p95 checkout latency from 410ms to 38ms. Next month we plan to test read-replica routing for merchant analytics."`
- **Technical / Academic**: Keep precision and formal neutrality. De-slopping technical prose means removing puffery (`pivotal`, `groundbreaking`), unverified claims, and redundant transitions—never inject casual slang or snark.
