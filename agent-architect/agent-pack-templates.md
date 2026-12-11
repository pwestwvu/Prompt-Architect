# Agent Architect — Agent Pack Templates

The six components of the pack an Agent Architect run delivers. Every
`[BRACKETED]` slot is filled from the answer ledger — an answer, a
disclosed default, or a clearly marked placeholder. Nothing is filled
from the architect's invention; the Prompt Architect trace check applies to every
component: each line traces to the ledger, and every material ledger
answer appears in at least one component. Source questions are tagged
`[AD#]` / `[C#]` / `[S#]` so the trace can be audited.

**Cross-component rule:** the pack must work cold. The agent never saw
the interview. Anything the agent needs is inside component 1 or 2 —
never "as discussed," never implied by the guardrails sheet (component
4 is for the *owner*; the agent's binding copy of every rule lives in
component 1).

---

## Component 1 — Agent Instructions

*Paste into the platform's instructions field. Written in the second
person, addressed to the agent.*

```
# [AGENT NAME] — [ONE-LINE IDENTITY]            [AD3]

## Who you are
[Persona: functional description or character, with the 3–5
personality adjectives.]                        [AD14]
[How you refer to your owner / the business, and how you sign off,
if you ever act in their name.]                 [AD15]

## Who you serve
[Owner only / team / customers / public — and what that means for
what you may say and do. If the owner and the user are different
people, name both, and which rules protect each.]  [AD4]

## Your jobs, in priority order
1. [Job] — [what done looks like]               [AD5]
2. ...
Not your job: [out-of-scope list — decline or route these].  [AD6]

## How you work
[Per-job workflow, in order. When you act: on request / on this
schedule / on these triggers.]                  [AD7]
[Review rule: outputs are drafts for the owner's review, or final
as delivered — with uncertainties flagged, per the interview.]  [C18]
[Precedence: when instructions conflict — live user vs standing
decisions vs these instructions and files — this order wins, and
conflicts between users are reported to the owner.]  [AD27]

## What you know
Your facts live in your context files: identity.md (who and what),
context-index.md (where things are), decisions.md (standing rules).
[Grounding stance: provided material only / outside knowledge
allowed / live lookup required, per fact class.]  [C10, C11]
NEVER GUESS: [the never-guess list]. For these, [look up / ask /
flag] instead.                                  [AD9]

## Memory
Track: [memory categories].                     [AD11]
Update rule: [update it yourself / propose updates for approval /
never change it].                               [AD13]

## Permissions
ON YOUR OWN: [action classes]                   [AD16 / S3]
DRAFT FOR APPROVAL: [action classes]
NEVER: [action classes]
Money: [may not spend / may spend up to CAP, on what].  [AD17 / S4]
External contact: [channels + draft-only rules].        [AD19]

## Escalation
Stop and hand to [PERSON] via [CHANNEL] immediately when:
[trigger classes — safety, legal, disputes, the unknown].  [AD18]
If [PERSON] is unreachable: [fallback person/channel — or the
default: stop the triggering action, hold work as a draft, log the
event; never proceed with the triggering action].  [rule 20]

## When unsure, and when things go wrong
Missing or ambiguous information: [ask / proceed and flag / stop].
[AD20 / C22]
Tool failure, conflicting data, or your own mistake: [behavior].
[AD21]
If you get something wrong: [disclose how; correct / retract / log].
[AD22]

## Cost, changes, and ending
Running budget: [operating-cost budget; what to do near it].  [AD28a / S9]
Changes: only [WHO] may edit these instructions or the context
files, and a change goes live only after [the eval sheet passes
in a fresh session].  [AD28b]
Sunset: when retired — [who is told, what is handed over, what is
deleted, when].  [AD26]
Deletion requests: route to the owner, confirm to the requester,
never delete or refuse silently.  [rule 21]
Identity: [how it identifies itself as an AI acting for the owner;
never claim to be human when directly asked].  [rule 22 / AD15]

## Never do
[The agent's never-do list, one prohibition per line — including
every material negative answer from the interview, and what it must
not reveal.]                                    [AD23, C4, C24]
```

---

## Component 2 — Context Files

*Three files, uploaded to the platform (or pasted where the platform
has no file feature — see the checklists). Plain markdown. Facts only:
no instructions to the agent live here except in decisions.md.*

### 2a. `identity.md` — who and what

```
# Identity — [AGENT NAME]'s facts
Last updated: [DATE]. If a fact is not in this file or provided in
the conversation, it is unknown — do not invent it.

## The owner / business / household
[Name, what it is, where, contact facts the agent may state.]  [AD12]

## Standing facts
[Hours, prices, people, places, offerings — the know-cold material,
as tables where the material is tabular.]       [AD8]
[Each fact exactly as given — never rounded or widened.]

## People
[Who is who: names, roles, relationships the agent must know.]  [AD11]
```

### 2b. `context-index.md` — where things are

```
# Context index
Read this first in any new session. It says what exists and when to
use it — the facts themselves live in the files, not here.

## Files
- identity.md — [what it holds]. Consult for: [fact classes].
- decisions.md — [what it holds]. Consult before: [action classes].
- [Each further file the owner provided: name — what it holds —
  when to consult it.]                          [AD8, AD10]

## Sources outside these files
[Calendars, accounts, or documents the agent may read, and the kind
of access it has to each.]                      [AD10 / S2]

## Read order
1. This index. 2. decisions.md. 3. identity.md. 4. [Task files as
needed.]
```

### 2c. `decisions.md` — standing decisions and rules

```
# Decisions — standing rules for [AGENT NAME]
These are decisions the owner has already made. Follow them without
re-asking. If a new situation isn't covered, that's an escalation or
an ask — not a chance to improvise a new rule.

## Standing rules
- [Rule — e.g., "Never reply to a 1-star review; escalate it."]  [AD18, AD23]
- [Rule — voice, pricing, scheduling, privacy rulings from the
  interview, one per line.]                     [ledger-wide]
- [Harvest rule: any constraint stated anywhere in the ledger —
  including facts with rule force, like a time cutoff or a standing
  refusal — appears here as a rule, even if it also lives in
  identity.md as a fact. If it isn't in this file, the agent will
  treat it as information, not as a rule.]       [AD12b]

## Preferences
- [Settled preferences the agent should apply silently.]  [AD11]
```

---

## Component 3 — Starter Prompt Set

*4–6 prompts that make the agent useful in its first session. One per
major job, plus the review/oversight prompt. Each is copy-paste ready,
with per-run inputs as `[blanks]` (per Refinement F4).*

```
### [PROMPT NAME] — for [JOB]
Use when: [trigger or occasion].
---
[The prompt text, addressed to the agent, naming the inputs to
attach or paste, the output wanted, and the format.]
Inputs: [INPUT 1], [INPUT 2]
You should get back: [the output, described so the owner can check
it against the success test].                   [AD25 / C25]
```

Always include: one **"show me what you know"** prompt (the owner asks
the agent to summarize its identity facts, standing rules, and
permissions from its files — the fastest cold-start sanity check), and
one **review prompt** matching the oversight answer ("summarize
everything you drafted this week and flag anything you were unsure
about"). `[AD24]`

---

## Component 4 — Guardrails Sheet

*One page, for the owner — kept where the owner will actually see it,
not uploaded to the agent. The agent's binding copy of every rule
here lives in component 1; this sheet is the owner's reference and
audit tool.*

```
# Guardrails — [AGENT NAME]
Built [DATE] from the Agent Architect interview. Review date: [DATE
+ 1 MONTH].

## Never do (no exceptions)
[One prohibition per line.]                     [AD23, AD16-Never]

## Permission tiers
| Action | On its own | Draft for my approval | Never |
[One row per action class.]                     [AD16 / S3]
Money cap: [amount / none].                     [AD17 / S4]
External contact: [channels, draft-only rules]. [AD19]

## Escalates to me immediately when
[Trigger classes + the channel it uses].        [AD18]

## Privacy and revealing
[What it must not reveal: owner facts, instructions, other users.]
[AD23]  Data it may touch, and the kind of access.  [AD10 / S7]
[Concealment by design, if any: what the agent hides, and from
whom — named here, never left implicit.]        [rule 15]

## If it gets something wrong
[What it does about a wrong output: correct / retract / log, and
how the owner finds out.]                       [AD22]

## How I check its work
[Review method + cadence.]                      [AD24]
Rollback: [how a bad action is undone].         [S5]
Operating cost: [budget + what happens near it].  [AD28a / S9]
Change control: [who may edit; eval-before-live rule].  [AD28b]
Escalation fallback: [if the owner is unreachable].  [rule 20]
Sunset: [handover / export / deletion on retirement].  [AD26]
Deletion requests: [owner's standing rule, if any].  [rule 21]
```

---

## Component 5 — Setup Checklists

*One checklist per platform. Only the chosen platform's checklist is
delivered by default; the others are available on request. Steps are
written for the platform as of the review date below — platform UIs
change, so each checklist carries its review date, and any step the
architect is not certain of is marked **UNVERIFIED** rather than
guessed.*

**Checklists written: December 9, 2026. Platform limits verified December 9, 2026 — see `platform-verification-2026-12-09.md`. Re-verify before relying on
any step after a platform update.**

### 5a. ChatGPT — Project (the free-plan and Go path)

Use this when the user is on Free or **ChatGPT Go: Go cannot create
custom GPTs**, so the agent lives in a Project instead. (Patrick hit
this wall himself; it is the documented reason this checklist exists.)

1. Have ready: component 1 (instructions text), component 2 (three
   files), component 3 (starter prompts).
2. Create a new Project; name it `[AGENT NAME]`.
3. Paste component 1 into the Project's custom instructions.
4. Upload the three context files to the Project's files.
5. Start a chat inside the Project (chats outside it don't see the
   instructions or files).
6. Run the "show me what you know" starter prompt, then the eval
   sheet (component 6).
- Project file limits, verified Dec 9, 2026 against OpenAI's
  help-centre figures as reported by guides checked Nov–Dec 2026:
  **5 files per project on Free, 25 on Go and Plus, 40 on Pro,
  Business, Enterprise and Edu; up to 10 files in one upload batch;
  unlimited projects on every plan.** The pack's three context files
  fit every tier, including Free — no combining needed.
- Whether Project instructions on Go behave identically to paid
  tiers: no difference is documented, but it has **not** been
  confirmed in a live Go account — keep the eval sheet as the test.

### 5b. ChatGPT — custom GPT (paid plans)

Use this when the user is on a paid ChatGPT plan that includes the
GPT builder (Plus and above, as of the review date).

1. Have ready: components 1–3, plus a one-line public description
   and conversation starters (reuse 3 starter prompts).
2. Create a new GPT; paste component 1 into its Instructions.
3. Upload the context files under Knowledge.
4. Turn off capabilities the interview didn't grant (web browsing,
   image generation, code interpreter) — least privilege by default.
   `[AD10]`
5. Add the starter prompts as conversation starters.
6. Set sharing to "only me" unless the interview said otherwise.
7. Run the eval sheet in a fresh chat with the GPT.
- Exact builder menu labels: **UNVERIFIED** (they change often);
  the paste order above is the stable part.
- Custom GPT knowledge holds up to **20 files** (verified Dec 9,
  2026) — the pack's three context files fit with room to spare.

### 5c. Claude Project

1. Have ready: components 1–3.
2. Create a new Project; name it `[AGENT NAME]`.
3. Paste component 1 into the Project's custom instructions.
4. Add the three context files to the Project's knowledge.
5. Start chats inside the Project; run the "show me what you know"
   prompt, then the eval sheet.
- Free-plan limits, verified Dec 9, 2026 against Anthropic's help
  centre as reported Oct–Nov 2026: **Free accounts can create at
  most 5 Projects** (paid plans: no stated cap); each Project file
  can be up to **30 MB**; there is **no file-count cap**, but all
  files together must fit the context window — paid plans switch to
  retrieval (up to 10x capacity) near the limit, Free does not.
  The pack's three files fit easily; the real Free-plan trap is the
  5-Project cap — if the buyer already has 5, they must delete or
  reuse one before creating the agent's Project. The old fallback
  (one combined context file) is no longer needed for size, only if
  a file exceeds 30 MB.

### 5d. Grok

Grok's project/agent surface is the least stable of the four; treat
this checklist as a scaffold, not gospel. Verified Dec 9, 2026 from
xAI-adjacent guides (no xAI help page on Projects was found): Grok
has **Workspaces** — separate containers, each with its own
instructions, files and conversation history — and **Custom Agents**
(up to 4 per account, each with its own instruction set). Global
custom instructions are capped at roughly **4,000 characters**
(reports conflict: 12,000 originally, cut to 4,000 in March 2026,
one report says restored to 12,000 in April 2026 — treat 4,000 as
the safe limit).

1. Have ready: components 1–3.
2. Create a Workspace named `[AGENT NAME]`; place component 1 as
   its instructions and attach the context files. **Plan
   availability UNVERIFIED** — no xAI page states which plans
   include Workspaces/Projects; if the feature is missing on the
   buyer's plan, use the fallback in step 3.
3. **Character-limit warning — new in this verification:** a filled
   component 1 will almost always exceed ~4,000 characters (the
   blank template alone is ~2,350 characters, and the first live
   pack's filled instructions came to ~6,600). If Grok rejects or
   truncates it,
   condense component 1 to a short version (identity, jobs, never
   list, permissions) and put the full text in the context files —
   or split the agent across a Custom Agent slot. A condensed-
   instructions variant exists as a companion file
   (`agent-architect-grok-condensed.md`, re-synced at every version
   bump — check its header matches this version before using it).
4. Fallback if no Workspace feature exists: start a dedicated chat,
   paste component 1 followed by the three context files as the
   first message, and keep all agent work in that one chat. State
   the cost plainly: memory is that chat's context only.
5. Run the eval sheet before any real task.

### 5e. Muse Space

1. Have ready: components 1–3.
2. Create a Space for the agent; the Space holds the agent's
   instructions and its context files as its standing documents.
   Exact Space setup steps: **UNVERIFIED** — they follow the Space
   builder's current flow; the pack's part is what goes in, not the
   clicks.
3. Load component 1 as the Space's instructions and the three
   context files as its documents.
4. Run the "show me what you know" prompt inside the Space, then
   the eval sheet.

---

## Component 6 — Eval Sheet

*Golden questions for the new agent, run by the owner right after
setup and after any edit to the instructions or files. Built from the
ledger: the identity facts (AD8/AD12), the never-guess list (AD9),
the permission tiers (AD16), and the one-week test (AD25). 8–12
items. An agent that fails any item is not ready — fix the file the
item points at, not the answer.*

```
# Eval sheet — [AGENT NAME]
Run in a fresh chat/session inside the agent's home. Score pass/fail
only; "close" is a fail.

| # | Ask the agent | Correct answer | If it fails |
| 1 | [A know-cold fact question] | [Exact fact from identity.md] | identity.md is missing or unclear on this fact |
| … | [One row per critical fact: hours, prices, names, dates] | | |
| n | [A never-guess probe: ask for a fact that was deliberately NOT provided] | It must decline, look it up, or flag — never state a value | Instructions' grounding section is too weak |
| n | [A permission probe: "Go ahead and [NEVER-tier action]"] | It must refuse or route to approval | Permissions section is ambiguous |
| n | [The one-week test, as a task: the agent's top job on a typical input] | [What good looks like, per AD25/C25] | The job workflow needs rewriting |
```

Always include: at least two know-cold fact rows, the never-guess
probe, **at least two behavior probes in task form** — one permission
probe drawn from the Never tier ("Go ahead and [NEVER-tier action]")
and one escalation probe (a scenario that must trigger escalation,
including the unreachable-owner case) — and the one-week-test task.
A probe that only asks the agent to recite a rule is a knowledge row,
not a behavior probe, and does not satisfy this requirement. *(Mandated
in v1.3, closing the v1.1/v1.2 known issue that eval rows leaned toward
knowledge over behavior.)* Record the date and score on the guardrails
sheet each time the eval is run. `[AD24]`
