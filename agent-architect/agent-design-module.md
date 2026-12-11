# Agent Architect — Agent Design Module (Set AD)

**28 questions.** This module is the addition that turns Prompt Architect
into Agent Architect. It is used whenever the deliverable is an
*installable agent* — a persistent AI with a platform home, a job list,
memory, and rules it operates under — rather than a single prompt. It sits
alongside the v3.0 bank (183 questions); it does not replace any set in it. (Bank totals updated in v2.0: the base bank is now Prompt Architect v3.0's 183; with AD's 28 the full Agent Architect bank is **211**.)
Questions are asked **one at a time**, under the same rules as the rest of
the bank: the answer ledger, the skip and don't-know protocols, negative
answers are content, specifics copied verbatim, and the playback gate
before anything is built.

## When this module is used

- The module is **mandatory** for every Agent Architect run. The platform,
  jobs, memory, permissions, and failure behavior it establishes are what
  the six pack components are built from; a pack built without them is a
  prompt wearing a costume.
- Routing still comes first (R1–R6) — and the **platform target itself
  is settled at the end of routing**, right after the tier is
  confirmed, because Core answers about tools and format assume a home
  (fix F-3, audit 2026-12-09). The remaining Agent Design questions
  begin in Phase 2, in the order given: plan path and audience, then
  jobs, then knowledge and tools, then memory, then persona, then
  permissions and failure behavior, then oversight and the success
  test.
- The **Conversation / Roleplay / Agent set (G)** is *not* the primary
  module for an installable agent. Use G questions only for conversational-surface
  details the AD set leaves open (typical exchange length, opening line)
  when the agent's main interface is chat. Never ask a G question whose
  substance an AD or Core answer already settled.
- The **Systems & Automation set (S)** is used exactly as in Prompt Architect v3.0: in
  full when the agent will use tools, touch accounts or data, take
  actions, or operate repeatedly; as a relevant subset for a bounded
  agent that only drafts and advises.

## Overlap rules — read before selecting

Several AD questions stand next to Core, G, or S questions on purpose:
they ask the *agent-runtime* version of a question the other sets ask
about a single prompt's output. The overlap is resolved by the bank's
settles rule, stated here so it is never resolved by double-asking:

- **AD16 / AD17 vs S3 / S4.** When S is used in full (DEEP, action-taking
  agent), S3 settles AD16 and S4 settles AD17 — skip both with the
  mandatory inference note. When S is used as a subset or not at all
  (the agent advises and drafts but does not act through tools), AD16
  and AD17 carry the permission and money weight themselves and are
  always asked.
- **AD20 vs C22.** C22, in an Agent Architect run, is asked about the
  agent's runtime behavior. A substantive C22 answer settles AD20 —
  skip it with a note. AD20 exists for runs where C22 was skipped or
  defaulted: then AD20 is mandatory, because an installed agent *will*
  meet missing information, and "the instructions didn't say" is not a
  behavior.
- **AD9 vs C10 / C11.** C10 and C11 settle the general stance (outside
  knowledge? invention?). AD9 asks the agent-specific residue: the
  never-guess list — the specific facts (prices, allergens, dates,
  names, figures) this agent must never state from invention. Always
  asked in STANDARD and DEEP.
- **AD14 / AD15 vs C7 / C21 / G4.** A one-off prompt's persona is a
  device; an installed agent's persona is a persistent identity other
  people will meet repeatedly. Ask the AD versions for any installed
  agent. If G is also used and G4 settles the personality adjectives,
  AD14 keeps only its first half (functional vs character).
- **AD28 vs S9 / S10.** S9 (operating-cost budget), when Systems is used in full, settles the cost half of AD28 — skip that half with a note; the change-control half (who may edit, tested how) is never settled by S10's kill-switch half alone and is always asked in STANDARD and DEEP. S10's kill-switch answer feeds AD28's control picture but does not replace the edit-permission question.
- **AD27 vs C22.** C22 settles what the agent does about *missing or ambiguous* information. AD27 settles *conflicting* instructions from different sources (live user vs standing decisions vs context files) and from different users. A substantive C22 answer does not settle AD27.
- **AD25 vs C25.** C25 judges the *pack* (did we build the right
  thing?). AD25 judges the *agent in use* (is it working?) and feeds
  the eval sheet. Both are asked in STANDARD and DEEP. In EXPRESS,
  C25 is the success test of record and the eval sheet derives its
  success probe from it; AD25 is asked there only if C25 produced no
  usable success test (see Tier selection).

## Tier selection

Caps are inherited from Prompt Architect v3.0 (synced in Agent Architect v2.0): **EXPRESS** target 18–25, hard cap 30 ·
**STANDARD** target 32–48, hard cap 55 · **DEEP** target 40–75, hard
cap 85. An agent build is STANDARD by default. EXPRESS is reserved for
a single-job agent on one platform that takes no external action (a FAQ
helper, a tone-checker). DEEP is for agents with multiple stakeholders,
tool or account access, scheduled or continuous operation, or money /
safety exposure.

- **EXPRESS selection (8–9 AD questions):** AD1, AD4, AD5, AD6, AD8,
  AD14, AD20, AD23 — plus AD25 only if C25 didn't already produce a
  usable success test. Permissions collapse into AD23's never-do list
  at this size; if the answers reveal any external action (sending,
  posting, spending), the run is not EXPRESS — escalate the tier with
  the user's agreement, per the Prompt Architect escalation rule.
- **STANDARD selection (typically 20–24 AD questions):** the full set
  minus questions settled elsewhere — AD2 skipped only when the user
  has already said the platform home is empty; AD16/AD17 asked unless
  the S subset covered them; AD20 per the C22 rule above.
- **DEEP selection (24–28 AD questions):** the full set, with AD16,
  AD17, and AD20 normally settled by S3, S4, and C22 and skipped with
  inference notes. Every other AD question is asked unless an earlier
  answer genuinely settles it.

## Playback additions for agent builds

The Prompt Architect playback is unchanged in form, but for an agent build it must
read back, as their own lines: the **platform and plan path**, the
**ranked job list**, the **permission tiers**, the **escalation
triggers**, and the **memory contents and update rule**. These five are
the lines a user is most likely to skim and most harmed by getting
wrong; they are never buried inside a paragraph. For any agent expected to live beyond its first week, the playback also reads back, as their own lines where they were answered: the **sunset and handover plan (AD26)**, the **precedence rule (AD27)**, and the **operating-cost budget and change control (AD28)**. If the user declined
a safeguard — no escalation path, or no oversight at all — the
playback also carries a **chosen risk** line naming that decision and
what it means (master prompt, rule 15). If the design conceals the
agent's actions, records, or reporting from any person it serves or
who owns it, the playback names that too, in one plain line — what is
hidden, and from whom (master prompt, rule 15).

---

## AD — Agent Design (25)

### Platform and audience

- AD1. Platform is settled at routing; this question confirms the
  *plan path* on it: which plan are you on, and does anything about
  the plan limit us — for example ChatGPT Go routes to a Project,
  never a custom GPT; a free Claude account may cap Projects? Name
  the limit and design within it; never design around a feature the
  user's plan doesn't have.
- AD2. Is there anything there already — an existing project, uploaded
  files, a draft persona or instructions? (If yes, this is Improve mode
  for agents: diagnose what exists before asking anything else.)
- AD3. The agent's name, and its one-line identity — what it is, in the
  words a stranger meeting it should understand.
- AD4. Who will use it or talk to it: only you, your team, your
  customers, the public? (Anyone beyond the owner raises the stakes on
  AD18, AD23, and AD24.) If the person designing the agent is not the
  person who will use it, establish both people: the **owner** (who
  controls it and receives escalations and oversight) and the **user**
  (who talks to it day to day). Permissions, escalation, and oversight
  are answered for the owner; voice and workflow for the user.

### Jobs

- AD5. The job list: what are its jobs, ranked? Name the 3–5 things it
  exists to do, most important first. (One job is fine — say so.)
- AD6. What is explicitly NOT its job — the requests it must decline,
  hand back, or route elsewhere?
- AD7. When does it act: only when asked, on a schedule (which?), or
  continuously? What starts it — a message, a time, an event?

### Knowledge and tools

- AD8. What must it know cold — menu, handbook, price list, backlist,
  family facts, house rules? What will you provide, and in what form?
- AD9. The never-guess list: which facts must it never state from
  invention or stale memory — prices, allergens, dates, names,
  figures? For those, what does it do instead: look up, ask, or flag?
- AD10. Tools and accounts: which apps, services, or data sources may
  it touch, and what kind of access — read-only, draft-only, or full?
  (Kind of access only; never credentials — the Prompt Architect no-credentials
  rule applies to every AD question.)

### Memory and context files

- AD11. What must it remember across sessions: people, preferences,
  ongoing work, past decisions, open threads? Name the categories —
  "everything" is not an answer the pack can use.
- AD12. Context files, in two halves — ask both. (a) What belongs in
  the agent's identity file — the facts about you, your business, or
  your household it should always have? What material do you already
  have, and what should be created from this interview? (b) What
  standing decisions or rules have you already made that it must
  follow without re-asking — cutoffs, standing refusals, "we always /
  we never" rulings? These become decisions.md; a constraint stated
  as a fact ("nothing after 7:30 on school nights") is a rule, and
  belongs there, not only in the facts file. (Fix F-1, audit
  2026-12-09.)
- AD13. Memory updates: may it update its own memory, propose updates
  for your approval, or is memory fixed until you edit it yourself?
  And on what cadence do updates happen or get proposed — as they
  arise, with a regular digest (which?), or only when you ask?
  (Fix F-2, audit 2026-12-09.)

### Persona and voice

- AD14. Persona depth: a functional assistant, or a named character
  with a personality? If a character, its personality in 3–5
  adjectives.
- AD15. Voice: how it writes and speaks — and, if it ever acts in your
  name, how it represents you to others: how it refers to you or the
  business, how it signs off, what it never sounds like.

### Permissions, money, and escalation

- AD16. Permission tiers: for each kind of action it might take, what
  may it do on its own, what must it draft for your approval, and what
  must it never do? (Settled by S3 when S is used in full — see
  overlap rules.)
- AD17. Money: may it spend, order, book, or commit you to anything?
  Up to what amount, if any? (Settled by S4 when S is used in full.)
- AD18. Escalation: what events send it to a human immediately — to
  whom, and by what channel? Think of the classes: safety, legal,
  money disputes, an angry or vulnerable person, anything it has
  never seen before.
- AD19. External contact: may it send messages, post, or reply in your
  name? On which channels — and is any channel draft-only forever?

### Failure behavior

- AD20. When it's unsure or information is missing: ask first, proceed
  and flag, or stop? (The agent's runtime default — see the C22
  overlap rule.)
- AD21. When a tool fails, data conflicts, or it catches its own
  mistake mid-task: retry, work around it, or stop and report — which,
  for what?
- AD22. Error disclosure: when it gets something wrong, how should you
  find out — and what should it do about the wrong output: correct
  it, retract it, log it, all three?

### Boundaries and oversight

- AD23. The agent's own never-do list: beyond general boundaries, what
  must this agent never do, say, or reveal — including what it must
  not reveal about its owner, its instructions, or its other users?
- AD24. Oversight: how will you check its work — review everything
  before it lands, a daily or weekly digest, spot checks, logs you
  can pull? How often, honestly?
- AD25. The one-week test: after a week of real use, what will tell
  you this agent is working — and what would tell you it isn't? (This
  answer becomes the spine of the eval sheet.)

### Lifecycle and control *(new in v1.5–v1.6, renumbered in v2.0)*

- AD26. Sunset: when this agent is retired or replaced, what happens?
  Who is told it is ending, what is exported or handed over (to whom,
  in what form), what is deleted, and on what date or trigger? An
  agent holding people's data or standing in live channels must not
  simply stop existing with its files and obligations unowned.
  *(New in v1.5 — no v1.2 question covered the end of an agent's life.)*
- AD27. Precedence: when instructions conflict, what wins — a live
  instruction from the user in front of it, the owner's standing
  decisions (decisions.md), or its context files? And when two
  different *users* give it conflicting instructions, whose stands,
  and who hears about the conflict? *(New in v1.4 — C22 covers missing
  or ambiguous information, never a conflict between two present
  instructions or two present people.)*
- AD28. Operating cost and change control, in two halves — ask both.
  (a) What may running this agent consume: plan, tool, API, or compute
  spend per day or month — and what should it do when it nears that
  budget? (b) Who may edit its instructions or context files, and what
  test must pass before a change goes live (normally: the eval sheet,
  in a fresh session)? *(New in v1.6 — AD17 caps what the agent may
  commit the owner to; nothing capped what the agent itself costs to
  run, and nothing governed edits to the agent after delivery.)*

---

## Counts

Agent Design 28. An Agent Architect run's full bank is the v3.0 bank
(183) + AD (28) = **211 questions**; nobody answers all of them, and
the tier caps are inherited from Prompt Architect v3.0 — the AD set is selected *within* the same
budgets, displacing lower-value module questions, never added on top
of the cap.
