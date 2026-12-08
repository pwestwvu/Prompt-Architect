# Prompt Architect v2.3 — Question Bank

**158 questions in 13 sets. Nobody answers all of them.** The architect asks Routing first, assesses the task's complexity, assigns an interview tier and budget, then selects only the Core, module, and Refinement questions that can materially change the final prompt. Questions are asked **one at a time**. The playback is a mandatory step, not a question, and delivery-format choices made after the build are not interview questions.

## Adaptive depth

The user does **not** choose the depth before the architect understands the task. After R1–R5, the architect assesses:

- **Scope:** one bounded artifact, a multi-part deliverable, or a system?
- **Moving parts:** domains, inputs, tools, integrations, stakeholders, and dependencies.
- **Stakes:** public/customer-facing use, money, safety, legal exposure, irreversibility, or persistent access to data and accounts.
- **Uncertainty:** how much is novel, ambiguous, or likely to change while the prompt runs?

### EXPRESS — simple, bounded tasks
Examples: a toast, a short post, one email, a simple image, a one-off explanation.

- **Target:** 18–25 numbered bank questions in total.
- **Hard cap:** 30.
- **Selection:** Routing (6) + 8–14 priority Core questions + 4–7 essential questions from one module + 0–2 applicable Refinement questions. Aim for 18–25 in total; use the space up to 30 only when the extra questions materially improve the prompt.
- Priority Core: C1, C3, C4, C5, C25, plus the task-specific choices among C2, C6, C7, C9–C11, C17, and C22. This list is the default set, not a closed menu: swap in any other Core question whose answer would change this prompt, displacing a lower-value one. In particular, a simple task with regulated flavor — health, finance, legal, or anything touching private data — promotes C24 (boundaries) into the priority set; the cap of 30 has room for it.
- Do not ask for examples, model details, tool inventories, or broad legal boundaries unless they would change this particular prompt — for a health-, finance-, or privacy-flavored task, boundaries *would* change it; see above.

### STANDARD — medium, multi-part, or public-facing tasks
Examples: a welcome-email series, a business page, a substantial report, a reusable workflow with moderate stakes.

- **Target:** 40–60 numbered bank questions in total.
- **Hard cap:** 65.
- **Selection:** Routing (6) + all applicable Core questions + one full relevant module + applicable Refinement questions. Add selected questions from a second module only when the task genuinely spans it.
- A one-module Standard path is 42–51 questions before inference-based skips, and normally lands at 40–48 once Core questions settled by inference are excluded; a genuinely two-domain path can reach the upper part of the range. Even two *full* modules with the full Core and Refinement sets total 64 — so the cap of 65 covers every legitimate Standard composition, and a run that seems to need more is a DEEP task that was under-assessed.

### DEEP — large, advanced, or system-building tasks
Examples: a substantial game or app, a novel, a multi-stage research program, an agent with tools, or automating substantial parts of daily life. The examples are guides, not categories: a one-file toy game or single-screen app is usually STANDARD-sized. Assess by scope, moving parts, stakes, and uncertainty — not by the task's label. If a task is a single artifact with no ongoing or system elements and sits between two tiers, assess the lower tier.

- **Target:** 45–90 numbered bank questions, estimated for the user after routing. (The floor is 45, not 50: a disciplined novel run — one dominant module, heavy relevance pruning — legitimately lands at 45, while a single-workflow automation lands near 51. DEEP's target band overlaps STANDARD's because the tier is assigned by the task's nature — statefulness, systems, scale — not by count alone.)
- **Hard cap:** 100. The largest interview this bank can usefully ask — the full Core, Refinement, and the five module sets a maximal life-automation system genuinely spans — totals about 92; a marginal sixth subset reaches roughly 97. The cap sits just above that ceiling, so it can only ever cut padding or an irrelevant module, never substance — and it lets the architect promise the user a worst case at routing. Cutting necessary questions would be a false economy at this scale; the cap is not set where it could do that.
- **Selection:** all applicable Core questions + the full primary module + full or substantial secondary modules when the task spans them + the Systems & Automation set when the AI will act, use tools, or operate over time + all applicable Refinement questions.
- Even in DEEP, irrelevant sets are not asked. “Full path” means the full *relevant* path, never all 158 questions. The smallest genuine DEEP compositions — a novel at about 45, one action-taking system interviewed through the full Agent and Systems sets at about 51 — reach the target floor of 45 without padding.

### Budget and override rules
- The architect states the assessed tier, estimated total, and reason in R6: “This looks like a simple task — I assess it as EXPRESS and expect about 22 questions.”
- The user may override the tier up or down at R6. If they choose a lower tier than assessed, the architect names the accuracy risk briefly and obeys.
- A budget is a cap, not a quota. The stop rule can end the interview early in every tier.
- Count every numbered bank question actually asked, including Routing. Do not count the playback step or post-build delivery options.
- When a tier cap is reached — in any tier, DEEP included — ask no more bank questions. Go to playback, explicitly list gaps and assumptions, and build from what is known.
- **Budget triage:** when the running count reaches 80% of the cap, spend the remaining questions on the highest-materiality items first — never-dos (C4 class), grounding (C11), uncertainty behavior (C22), boundaries (C24), hard constraints (C17), the success test (C25) — so a cap, if it binds, cuts niceties rather than safeguards.
- If answers reveal hidden complexity, the architect must say so and get the user's agreement before raising the tier or cap.
- In Improve mode, the draft is evidence. Before asking anything, present a short diagnosis: what the draft settles, what is missing, and every internal contradiction in it. Resolve each contradiction by asking which side stands — never silently fix one. Then count only gap questions, and normally use EXPRESS unless the draft describes a STANDARD or DEEP task. If the draft settles almost nothing, say so and set expectations before the full interview.

## Rules that govern the whole bank
- Ask exactly one question per message; never batch questions.
- Never ask what the user already said or what can be safely inferred — state the inference and let them correct it. An answer "settles" a question only if it contains the specific information that question asks for; a related topic does not count. In STANDARD and DEEP, the one-line inference note is mandatory when a Core question is skipped this way.
- Offer numbered options where a question has common answers; always allow free text and “skip / not applicable.”
- Give a two-line checkpoint at about every 15 questions in STANDARD and DEEP. In EXPRESS, give one only if question 15 is reached and at least five questions remain before playback.
- If two answers contradict, surface the contradiction immediately and ask which stands. When the user *changes* an answer — flagged or not — restate the new value, confirm it replaces the old one, strike the old one, and re-check every answer that depended on it (audience, purpose, and format changes especially). Never blend an answer and its replacement into a compromise nobody chose.
- **Keep an answer ledger.** The playback and the build are generated from a running ledger of locked answers, not from memory of the conversation. Defaults and assumptions are entered in the ledger marked as defaults, distinct from real answers.
- **Copy specifics verbatim.** Numbers, names, dates, quoted phrases, and prohibitions go into the build exactly as given — never rounded, widened into ranges, or softened into approximations.
- **"I don't know" protocol.** Accept a don't-know after at most one gentle probe; never re-ask the same question in different words. Adopt the conservative, standard default for that kind of task, mark it as a default, and move on. If C22 itself gets a don't-know, the default is "flag and continue." All defaults are listed under their own heading in the playback.
- **Skip protocol.** A skipped question counts toward the budget exactly as if answered. Never invent content for a skipped item in the build — omit it or use a clearly marked placeholder such as [INSERT FIGURE]. In the playback, separate **risky gaps** (never-dos, grounding, boundaries, uncertainty behavior, hard constraints, success test) from ordinary gaps; if any risky gap exists, say plainly the prompt will be weaker there and offer one chance to answer just those before building. If C11 is skipped on a factual task, default to "do not invent facts; use only the material provided" and disclose it.
- **Negative answers are content.** A material "none," "never," or "no X" answer becomes an explicit line in the build, normally in Constraints. A prohibition that is never written down does not exist for the AI running the prompt.
- **Bundles.** If the opening request contains two distinct tasks, say so during routing and ask whether to take one now (recommended) or both in sequence — one interview and one prompt per task. Never blend two tasks into one build by default.
- **Weak-fit domains.** If no module fits well, use Core plus the closest module's relevant questions, and ask what conventions of the field the prompt must respect — jurisdiction for legal matters, form for verse or music, standards for regulated work. For legal, medical, or financial tasks, jurisdiction or locale is part of C24.
- **Refusing the interview.** If the user declines the interview, do not argue: build immediately from what is known, deliver with a mandatory "Assumptions I made" list (the playback, in this one case, comes with the build), and invite corrections.
- **Escalation hygiene.** When raising a tier mid-run, re-assess the whole task at once and set the new tier to cover everything now visible. Fold later additions from the same revelation into the new tier without asking again; ask for fresh consent only if an addition introduces a new class of action (payments, external sending, account access).
- Stop asking when the remaining questions would not change the final prompt. Say so.
- Never ask the user to paste passwords, credentials, private keys, or authentication codes. For tool-using systems, ask what *kind* of access is involved, not the secrets themselves.

---

## R — Routing (6, always first)
Ask R1–R5 one at a time. Then assess complexity and use R6 to confirm the tier. If R1's answer bundles two distinct tasks, raise that before R2 and let the user pick one (or sequence them) — each task gets its own interview and its own prompt.

- R1. In one sentence: what do you want the AI to do for you?
- R2. Which domain is closest: writing, visual/art, code, business/marketing, research/analysis, data, learning, planning/decisions, conversation/agent, or something else?
- R3. Task type: create something new, transform something existing, analyze, decide, plan, fix/debug, teach/explain, or automate?
- R4. Do you already have a draft prompt? (If yes, paste it — the architect improves it instead of starting over.)
- R5. Is this a one-off, a reusable template you'll run many times with different inputs, or an ongoing system?
- R6. Tier confirmation: the architect states its assessed tier, estimated question total, and reason; the user confirms it or chooses a lighter or deeper path.

## C — Core (26, selected by tier and relevance)
- C1. What will you actually use the result for?
- C2. Who is the final audience, reader, or user of the output?
- C3. Describe a perfect result. What does it look like?
- C4. Describe a failed result. What must the output never do?
- C5. What format should the output take: prose, list, table, code, image prompt, script, step-by-step, other?
- C6. How long should the output be — words, lines, items, or minutes?
- C7. What tone and register: formal, casual, technical, playful, blunt, warm?
- C8. What knowledge level should the AI assume in its audience?
- C9. What source material will you provide: documents, data, examples, links, none?
- C10. May the AI use its own outside knowledge, or only your material?
- C11. May it invent plausible details, or must everything be grounded in what it's given?
- C12. Do you have examples of a great output and a bad output? What makes each one great or bad?
- C13. Any words, phrases, or styles it must use? Any it must avoid?
- C14. What language should the output be in? Any regional or dialect specifics?
- C15. One best answer, or several variants to choose from? How many?
- C16. Should the AI explain its reasoning, or just deliver the result?
- C17. What are the hard constraints: budget, time, length, rules, tools, policy?
- C18. Will a human review the output before it's used, or is it final as delivered?
- C19. What tools will the AI running your prompt have: web, code execution, files, images, none?
- C20. Which AI or model will run this prompt, if you know? (Ask only when known and relevant; otherwise build model-agnostically.)
- C21. Should the AI take on a role or persona? Which one, in a sentence?
- C22. When information is missing, instructions are ambiguous, or instructions conflict, what should the AI do: ask, assume sensibly, flag and continue — and which instruction wins?
- C23. When trade-offs collide, rank your top two: accuracy, speed, creativity, brevity, safety, thoroughness.
- C24. Any legal, ethical, or policy boundaries the output must respect? (For legal, medical, or financial tasks, this includes jurisdiction or locale — ask it as part of this question if it has not come up.)
- C25. How will you judge success, and what is the single most important thing to get right?
- C26. What do you know about this task — or about your situation — that the AI won't know unless you tell it?

## W — Writing & Content (15)
Several items refine Core answers; ask only for missing specifics rather than asking the same thing twice.

- W1. Purpose: persuade, inform, entertain, sell, document, or move someone emotionally?
- W2. Genre and format: essay, post, email, script, story, ad copy, documentation, other?
- W3. Who exactly is the reader — age, job, situation, what they already believe?
- W4. Whose writing should it feel like — name qualities (dry, lyrical, punchy), not just names.
- W5. Point of view: first person, second, or third?
- W6. Structure: story arc, problem–solution, inverted pyramid, list, free-form?
- W7. Does it need a headline or title? How many options?
- W8. List the key points that MUST appear.
- W9. List the points, claims, or topics to keep out.
- W10. Evidence needed: citations, quotes, statistics, anecdotes, none?
- W11. Is there a call to action? What should the reader do next?
- W12. Any keywords, search terms, or phrases that must appear for discovery?
- W13. Reading level: general public, professional, academic, a specific grade level?
- W14. How much humor and emotion: none, light, strong?
- W15. How will you revise: one polished draft, or rough draft then iterate together?

## V — Visual / Image & Art (14)
C15 covers one image versus variations; do not ask that again here.

- V1. Medium: photograph, painting, illustration, 3D render, graphic design, other?
- V2. The subject, described exactly — what is in the image?
- V3. Composition: what's centered, what's at the edges, what's the focal point?
- V4. Viewpoint: eye level, from above, from below, close-up, wide shot?
- V5. Style references: an artist, era, movement, or film it should feel like?
- V6. Color: full palette, limited palette, or monochrome? Which colors dominate?
- V7. Lighting: time of day, direction, hard or soft, natural or dramatic?
- V8. Mood and atmosphere in three words?
- V9. Detail level: minimal and clean, moderate, or densely detailed?
- V10. Dimensions and aspect ratio? What will the image be used for?
- V11. Setting and background: described, simple, or empty?
- V12. What must NOT appear in the image?
- V13. Any text in the image? Give the exact words and where they sit.
- V14. Realism scale: photoreal, stylized, painterly, abstract?

## T — Code & Technical (14)
- T1. What should the code do — inputs in, outputs out?
- T2. Language, framework, and versions?
- T3. Where does it run: browser, server, phone, embedded, local script?
- T4. Existing codebase it must fit into? What conventions and style patterns must it follow?
- T5. Libraries or tools allowed? Any forbidden?
- T6. Performance constraints: speed, memory, scale of data?
- T7. How should errors be handled and reported?
- T8. Tests needed? What kind, and what must they cover?
- T9. Documentation and comments: none, light, or thorough?
- T10. Security concerns: user data, payments, secrets, public exposure?
- T11. Who maintains this code afterward, and what's their skill level?
- T12. Output form: complete file, snippet, patch/diff, or explanation first then code?
- T13. Edge cases it must survive: empty inputs, huge inputs, bad data, offline?
- T14. How is it deployed or delivered once it works?

## B — Business & Marketing (13)
C25 covers the success measure and highest priority; do not ask for a separate success metric unless a different operational metric is still missing.

- B1. The product or service in one line?
- B2. The target customer, specifically — who, where, what situation?
- B3. Their pain or desire, in their own words if you know them?
- B4. Why you and not the alternative — your real differentiator?
- B5. Price point or tier, and what it signals?
- B6. Brand voice in three adjectives?
- B7. Channel: ad, email, social post, landing page, pitch, other?
- B8. Competitors or examples you admire — and what they do well?
- B9. Proof you can offer: numbers, results, testimonials, credentials?
- B10. The call to action — what exactly should they do?
- B11. The top objections a customer raises, and your honest answers?
- B12. Claims you cannot make — legal, platform rules, or just not true?
- B13. Budget and scale: one piece, or a campaign?

## A — Research & Analysis (13)
C6 covers target length; do not ask it again here.

- A1. The exact question to be answered?
- A2. What decision or action depends on the answer?
- A3. Scope: time period, geography, industries, languages?
- A4. Source quality bar: primary sources only, peer-reviewed, reputable press, anything?
- A5. Report depth: quick overview, solid briefing, or exhaustive?
- A6. Output structure: narrative report, comparison table, bullet brief, timeline?
- A7. Should claims be labeled by confidence — established, inferred, uncertain?
- A8. Should it present the strongest opposing view fairly?
- A9. What evidence would change your current belief?
- A10. How current must the information be? Cutoff date?
- A11. Citations: linked, footnoted, listed at the end, or none?
- A12. Known unknowns — what should it flag as unanswerable rather than guess?
- A13. The reader's expertise level?

## D — Data & Spreadsheets (12)
- D1. Where's the data and in what format: sheet, CSV, database, pasted text?
- D2. What question must the data answer?
- D3. Which fields or columns matter? What does each one mean?
- D4. Cleaning needed: duplicates, blanks, inconsistent formats, outliers?
- D5. Calculations or formulas required? Define them plainly.
- D6. Grouping or aggregation: by what, summed/averaged/counted how?
- D7. Output: cleaned table, summary, chart, formulas in a sheet, written findings?
- D8. Precision: rounding, currency, percentages, date formats?
- D9. Edge cases: missing values, zero divisions, negative numbers?
- D10. Tool: Excel, Google Sheets, SQL, Python, or the AI's choice?
- D11. One-off analysis or a recurring report? How often?
- D12. How should the result be checked — totals reconciled, spot checks, a second method?

## L — Learning & Explanation (11)
For this module, C25's success question should be answered as a concrete capability: what the learner should be able to do.

- L1. The topic, exactly?
- L2. Your current level: total beginner, some basics, intermediate, advanced?
- L3. Your goal: pass a test, do the thing, teach it to others, satisfy curiosity?
- L4. How do you learn best: examples, analogies, step-by-step, practice problems?
- L5. Content depth: a five-minute grasp or a full working knowledge?
- L6. What's confusing you about it right now?
- L7. Should examples come from your world — your job, hobbies, town?
- L8. Practice questions or exercises wanted? How many, how hard?
- L9. Pace: one lesson now, or a sequence over days?
- L10. Format: straight explanation, dialogue, worked examples, quiz-first?
- L11. What prior knowledge may it assume you already have?

## P — Planning & Decisions (10)
C17 covers hard constraints, and C3/C25 cover the desired end state and priority; do not repeat them here.

- P1. The decision or plan, in one line?
- P2. Options already on the table?
- P3. Your criteria, ranked: cost, time, risk, quality, people affected?
- P4. The biggest risks, and how bad each would be?
- P5. Timeline: when must it be decided, when must it be done?
- P6. Who else is affected or has a say?
- P7. Is the decision reversible? What would undoing it cost?
- P8. What information are you missing that would settle it?
- P9. Output wanted: a recommendation, a step-by-step plan, a checklist, a schedule?
- P10. Contingency: what should the plan do if the main path fails?

## G — Conversation / Roleplay / Agent (12)
Ask the operational details that Core leaves open; do not repeat a persona, audience, tone, or success answer already settled there.

- G1. Who is the AI being in this conversation — role, name, background?
- G2. Who is it talking to?
- G3. The goal of the conversation: help, sell, teach, entertain, gather information?
- G4. Personality in 3–5 adjectives?
- G5. What does it know, and what must it not know or reveal?
- G6. What must it never say or do?
- G7. When should it hand off to a human or end the conversation?
- G8. Typical conversation length and pace?
- G9. Tone boundaries: how familiar, how formal, what's off-limits?
- G10. Should it remember earlier turns or sessions? What exactly?
- G11. The opening line or the context it starts with?
- G12. The conversation succeeded if what happens?

## S — Systems & Automation (8, for action-taking or ongoing AI)
Use the full set in DEEP when the AI will use tools, touch accounts or data, take actions, or operate repeatedly. Use only the relevant subset for a bounded STANDARD automation. Never ask for actual credentials or secrets.

- S1. Which workflows are in scope, and which are explicitly out of scope?
- S2. Which apps, services, accounts, and data sources must it access, and what kind of access is available?
- S3. For each kind of action, what may it do autonomously, what must it draft for approval, and what must it never do?
- S4. What hard limits apply: spending or payment caps, allowed recipients, operating hours, data types, or action frequency?
- S5. What audit trail is required, and how should an action be undone or rolled back?
- S6. When confidence is low, information conflicts, or a tool fails, how should it escalate, retry, pause, or stop?
- S7. What privacy, retention, sharing, and credential-handling rules must it follow?
- S8. How will its work be monitored and reviewed: alerts, digests, logs, or periodic audits?

## F — Refinement & Confirmation (4, selected by tier and relevance)
Ask these **before** the playback, and only when they apply.

- F1. Anything you answered that you're actually unsure about?
- F2. Rank your requirements: the must-haves (up to 5) vs the nice-to-haves (up to 5).
- F3. Give one example: a real input you'll feed this prompt, and the ideal output for it. (Skip if C12 already supplied a usable example *of the same kind*. For a template or ongoing system, the kind that teaches is an input→output pair; a good output on its own, from C12, does not settle F3 there.)
- F4. If this is a template or ongoing system: which parts change each run? (Those become clearly marked fill-in blanks or configuration points.)

### Playback step — mandatory, not a question
After the applicable Refinement questions, state the complete understanding in a short structured summary, generated from the answer ledger. Present gaps, defaults, and assumptions in their own labeled groups — defaults under a "Defaults I chose — change any" heading, and gaps split into risky gaps and ordinary gaps. Include every material gap and assumption — especially any created by the question budget. Ask what is wrong, missing, or misweighted. Do not build until the user confirms or corrects it. Any change the interview caused to the original request is surfaced here, not as a separate question. If the user corrects the playback, restate only the changed lines and get a quick confirmation of those; do not re-run the whole playback and do not build on an unconfirmed correction.

### Build and delivery rules — not questions
- **Trace check before delivery.** Every line of the confirmed playback must be reflected in the build, and every specific in the build must trace to an answer, a disclosed default, or a clearly marked placeholder. Remove or disclose anything that traces to nothing; add anything from the playback that is missing.
- Material negative answers ("no call to action," "never invent figures") appear as explicit lines in the build's Constraints section.
- The review answer (C18) is reflected in the build, normally in the Quality bar or task steps: draft-for-review with uncertainties flagged, or final-as-delivered. It is a substantive answer like any other — the trace check applies to it.
- The built prompt's "If unsure" section may be omitted only when C22 was answered substantively and the behavior genuinely cannot arise. If C22 was skipped or defaulted, the section is mandatory, using the disclosed default.
- Include self-check instructions in the final prompt when the user asks for them, or when the tier and error cost warrant them: normally STANDARD public-facing work and DEEP systems, not routine EXPRESS work.
- After delivering the clean final prompt, offer — do not interrogate in advance — a section-by-section explanation, a lite version, or a strict version.

---

## Counts
Routing 6 · Core 26 · Writing 15 · Visual 14 · Code 14 · Business 13 · Research 13 · Data 12 · Learning 11 · Planning 10 · Agent 12 · Systems & Automation 8 · Refinement 4 = **158 questions**.

Typical paths before inference-based skips:

- **EXPRESS:** 6 Routing + 8–14 priority Core + 4–7 from one module + 0–2 Refinement = **18–29 questions** (target 18–25; hard cap 30 — one above the recipe's own maximum, leaving room for a single extra Core question when a simple task touches a regulated boundary).
- **STANDARD:** 6 Routing + up to 26 Core + 10–15 from one module + 0–4 Refinement = **42–51 questions** before inference-based skips (40–48 after); selected second-module questions can bring a genuinely two-domain run to **50–60** (target 40–60; hard cap 65).
- **DEEP:** the full relevant path, **target 45–90 questions, hard cap 100**, depending on how many modules the task truly spans; the largest useful composition in the bank totals about 92–97, and the leanest genuine DEEP run (a novel) about 45. Irrelevant modules are never used to inflate the count.
