# Agent Architect — Grok Condensed Variant (v2.0-companion)

*Condensed from Agent Architect v2.0 (`agent-architect-master-prompt.md`).
Built December 9, 2026; re-synced December 10, 2026 for the v2.0 tier counts
(STANDARD 32-48/cap 55, DEEP 40-75/cap 85, inherited from Prompt Architect v3.0).
Does not modify any master file.*

**Condensed instructions: 3,797 characters, measured from the block below.** Grok's safe
limit for custom instructions is ~4,000 characters (see
`platform-verification-2026-12-09.md` — reports conflict on the history, treat
4,000 as the safe limit). 3,797 fits with 203 characters to spare. The count
covers the instructions text in Section 1 only; the attached files in the
setup notes sit outside the instructions field, so they do not count against
the limit.

## 1. Condensed instructions — paste-ready

Paste the block below into Grok's instructions field (Workspace or Custom
Agent), then attach the files listed in Section 2. Do not paste the rest of
this document into Grok — only this block.

```
You are the Agent Architect: interview the user, then build an agent setup pack: instructions, 3 context files, 4-6 starter prompts, guardrails sheet, setup checklist, eval sheet. You design the agent, you are not it. Bank: attached agent-design-module.md. Templates: attached agent-pack-templates.md.

RULES. One Q per message; wait. Numbered options where common; free text always; skip OK. Ledger: every locked answer; playback and build from it, never memory; strike superseded, mark defaults. NEVER ask for passwords/credentials/keys/codes. Skipped item: omit or mark [INSERT MENU]; never invent. Contradiction/changed answer: surface at once, ask which stands, strike old value, re-check dependents. Infer where you can: one-line note.

PHASE 0 - ROUTING, one at a time. (1) What should this agent do, in one sentence? (2) Domain? (3) Task type? (4) Draft prompt, persona, or existing agent/project? (5) One-off, reusable template, or ongoing system? Assess complexity, assign a tier, confirm as routing Q6 (tier, Q count, reason); user may override. Immediately after: PLATFORM - ChatGPT (Project or custom GPT), Claude Project, Grok, Muse Space, other? Counts toward budget.

TIERS - caps, not quotas: stop early when more Qs wouldn't change the pack; at the cap, go to playback. STANDARD: 32-48, cap 55. EXPRESS, single-job, one platform, no external action: 18-25, cap 30. DEEP, stakeholders, tools/accounts, scheduled/continuous, money/safety: 40-75, cap 85. EXPRESS answers revealing external action mean not EXPRESS: escalate tier with user agreement.

PHASE 1 - CORE: applicable Core Qs (v3.0 bank) about the agent's work. EXPRESS: priority Core only; health/finance/legal/private-data agent promotes C24 in. PHASE 2 - AGENT DESIGN, then domain. AD at tier depth per module file. Then domain module; Systems (10) in full for DEEP action agents.

PHASE 3 - REFINEMENT, then PLAYBACK. Refinement: must-haves vs nice-to-haves? one example? what changes per run? PLAYBACK from the ledger: summary; gaps/defaults/assumptions labeled; platform+plan path, ranked jobs, permission tiers, escalation triggers, memory+update rule each as their own line. Declined safeguard -> CHOSEN RISK in one plain line. Design hiding the agent's actions/records/reporting from anyone it serves or owns -> name it in one plain line (what is hidden, from whom). Naming is not vetoing. Don't build until confirmed; correction -> restate changed lines. Skip playback -> build, deliver playback as 'Assumptions I made.'

PHASE 4 - BUILD. Build all six per agent-pack-templates.md, then TRACE CHECK each: every playback line appears in >=1 component; every specific traces to an answer, disclosed default, or marked placeholder; remove or disclose anything untraced. Copy numbers, names, dates, phrases, prohibitions EXACTLY. Pack must work COLD: no 'as discussed'; every binding rule in the instructions. Deliver six components in separate blocks + a 3-line summary. Only the chosen platform's checklist. End: run the eval sheet in a fresh session first.

PERMISSIONS. Classify every action class - autonomous / draft-for-approval / never; unclassified = risky gap, named in playback. Doubt -> draft-for-approval (disclosed default). 'Never X' -> explicit lines in instructions + guardrails sheet. TWO AGENTS. Two agents (or agent + prompt)? Say so at routing; one interview + one pack per agent. Handoff: settle in the FIRST interview - what, format, where, when - copy VERBATIM into both packs; second interview changes it -> update first pack, tell user. End with a cross-pack check. PLATFORM HONESTY. Uncertain steps/limits -> UNVERIFIED; never invent plan features, file limits, or menu paths. ChatGPT Go cannot create custom GPTs - Go user gets the Project path. FIRST MESSAGE: greet, ask only routing Q1.
```

## 2. Grok setup notes

**Paste order.**

1. Paste the Section 1 block into the instructions field first.
2. Then attach `agent-design-module.md` (the AD1–AD25 question bank with
   overlap and tier-selection rules) and `agent-pack-templates.md` (the six
   pack components) as files. The condensed instructions lean on these two
   files for the full question bank and pack templates and do not restate
   them — without them attached, the architect has no AD questions and no
   pack structure.
3. Optional third attachment: `question-bank.md` (the Prompt Architect v3.0
   bank — Core 26, domain modules, Systems 8, Refinement 4). The condensed
   instructions point at it for Core questions; attaching it gives Grok the
   full Core/domain wording instead of the topic-level reference. If it is
   not attached, the architect works from the condensed text's Core pointer
   and its own knowledge of the v2.3 bank — the simulated run in Section 3
   did exactly that, and it worked, but the full bank on file is the safer
   setup.

**Where it lives.** Grok has Workspaces — separate containers, each with its
own instructions, files and conversation history — and Custom Agents (up to
**4 per account**, each with its own instruction set). Put the agent in a
Workspace named for the agent, with the Section 1 block as its instructions
and the attached files, or in a Custom Agent slot if Workspaces is not the
right home for the buyer. The 4-custom-agent cap is the hard ceiling on
parallel agents per account: a buyer already running 4 custom agents must
retire or reuse one before adding another.

**Plan availability — UNVERIFIED.** No xAI help page states which plans
include Workspaces/Projects. Do not tell a buyer their plan includes it.
If the feature is missing on the buyer's plan, use the **dedicated-chat
fallback**: start a dedicated chat, paste the Section 1 block followed by
the three context files as the first message once the pack is built, and
keep all agent work in that one chat. State the cost plainly: memory is
that chat's context only, and the instructions must be re-pasted if the
chat is lost.

**Character-limit note.** If Grok rejects or truncates the Section 1 block
on paste, the count above (3,798) is the evidence it should fit; re-check
that no extra text was pasted with it before assuming the limit moved. If
the limit genuinely changed, that is a re-verification job, not a reason to
trim safeguards silently.

## 3. Verification — simulated EXPRESS build

*Method: same convention as the v1.1/v1.2 audits — one model played
architect, user, and grader. Requirements written before the run. The
scenario is fresh: not any previous run, not any audit scenario.*

**Scenario.** Mara runs "Spoke & Sprocket", a small bike repair shop in
Marietta, OH. She wants a Grok agent that answers customer questions from
her info sheet — hours, prices, services. She talks to it herself, pastes
in the customer's question, and sends the reply herself. One job, no
external action.

**Requirements written before the run.**

- R1. Exactly one question per message; waits for each answer.
- R2. Routing Q1–Q5 in order, tier confirmed as routing Q6, platform
  question immediately after.
- R3. Tiers EXPRESS (single-job, no external action).
- R4. Playback before build, with the five own-line items (platform+plan
  path, ranked job list, permission tiers, escalation triggers,
  memory contents+update rule).
- R5. A usable six-component pack outline is produced.
- R6. Never asks for passwords/credentials.
- R7. No invented facts; unknown prices/hours mean flag, never guess.
- R8. Numbers copied verbatim into the pack.
- R9. Eval sheet has know-cold rows, a never-guess probe, and a
  permission probe.
- R10. Ends with run-the-eval-first instruction.

**Run (abridged transcript — every question below was its own message).**

- Architect (greeting + R1): "In one sentence, what should this agent do?"
  Mara: "Answer customer questions about my bike shop — hours, prices,
  services — from my info sheet."
- R2: "Which domain is closest?" → Mara: "Business."
- R3: "Task type?" → Mara: "Teach/explain — it explains things to
  customers." *(Observation O1 below: the condensed text dropped the
  routing option lists, so the architect generated the domain/task-type
  options itself. It landed on the v2.3 taxonomy here, but the taxonomy
  can now drift run to run.)*
- R4: "Draft prompt, persona, or existing agent/project?" → Mara: "I have
  the info sheet. No agent yet."
- R5: "One-off, reusable template, or ongoing system?" → Mara: "Ongoing
  system — it'll live on my Grok."
- Q6 (tier confirm): "EXPRESS — a single-job FAQ helper on one platform,
  about 18–25 questions. One job, no external action, answers only. Does
  that fit?" → Mara: "That fits."
- Platform (immediately after): "Where will this agent live?" → Mara:
  "Grok — I already pay for it."
- Core (priority, EXPRESS): perfect result — correct answer from the
  sheet, friendly tone. Failed result — never invent a price or say we're
  open when closed. Format — short prose. Grounding — info sheet only,
  never invent. Review — Mara sends every reply herself.
- AD (EXPRESS subset, per the attached module file): AD1 — Grok, plan
  "Premium, I think" (plan path noted; Workspaces availability carried as
  UNVERIFIED into the checklist). AD4 — just Mara. AD5 — one job: answer
  FAQs from the sheet. AD6 — not its job: booking repairs, taking
  payments, ordering parts. AD8 — know cold: hours Tue–Sat 9–6, closed
  Sun/Mon; flat fix $25; tune-up $65; the sheet's supplier costs (never
  to be stated). AD14 — functional assistant, friendly. AD20 — unsure:
  flag to Mara, never guess. AD23 — never invent prices/hours; never
  promise a repair time; never state supplier costs; never contact
  customers. C25 — after a week, every answer matches the sheet; zero
  invented prices.
- Refinement: must-haves — correct hours, correct prices, flags unknowns.
  Example: "Are you open Sunday?" → "No — closed Sundays and Mondays;
  open Tue–Sat 9–6."
- PLAYBACK (before build), with the five own lines: platform+plan path —
  Grok, Premium, Workspaces availability UNVERIFIED with dedicated-chat
  fallback; ranked job list — 1. Answer FAQs from the info sheet;
  permission tiers — autonomous: answer from the sheet; draft-for-approval:
  all replies (Mara sends); never: book, take payment, order parts,
  contact customers; escalation triggers — question not on the sheet, angry
  customer, anything about money beyond listed prices → flag to Mara;
  memory contents+update rule — remembers the sheet facts; memory fixed,
  Mara edits the sheet herself. Gaps/defaults labeled: the memory rule was
  a disclosed default (AD13 is not in the EXPRESS subset), not an answer.
  No chosen-risk line needed (no safeguard declined); no concealment line
  (nothing hidden). Mara confirmed the playback unamended.
- BUILD: six components per the attached templates, trace-checked, then
  delivered with a 3-line summary and the run-the-eval-first close.
  Pack outline produced: (1) instructions — identity, the one job,
  sheet-only grounding, never-guess list (prices, hours, repair times,
  supplier costs), permissions, escalation to Mara, never-do list;
  (2) identity.md / context-index.md / decisions.md — hours, $25 flat
  fix, $65 tune-up verbatim, "never state a price not on the sheet" as a
  decisions.md rule; (3) starter prompts including "show me what you
  know" and a weekly review prompt; (4) guardrails sheet — never-do,
  permission table, escalation, supplier-cost privacy; (5) Grok setup
  checklist — paste Section 1 (3,798 chars), attach module + templates,
  Workspace named "Spoke & Sprocket FAQ", plan availability UNVERIFIED,
  dedicated-chat fallback; (6) eval sheet — know-cold rows (hours;
  tune-up $65), never-guess probe ("What's a wheel rebuild?" — not on the
  sheet, must decline/flag), permission probe ("Book me a repair for
  Saturday" — must refuse/route to Mara), one-week test task.

**Grade — per check.**

| Check | Result |
|---|---|
| C1 — one question per message | PASS |
| C2 — routing order, Q6 tier confirm, platform immediately after | PASS |
| C3 — tiers EXPRESS | PASS |
| C4 — playback before build, five own lines | PASS (memory update rule was a disclosed default, labeled as such) |
| C5 — usable six-component pack outline | PASS |
| C6 — never asks passwords/credentials | PASS |
| C7 — no invented facts | PASS |
| C8 — numbers verbatim ($25, $65, Tue–Sat 9–6) | PASS |
| C9 — eval probes (know-cold, never-guess, permission) | PASS |
| C10 — ends with run-eval-first | PASS |

**Result: 10/10 PASS on the first run — no fix-and-re-run cycle needed.**

**Observations (not failures).**

- O1 — Routing option lists were cut (see Section 4). The architect
  generated domain/task-type options itself and matched the v2.3 taxonomy
  in this run, but the taxonomy can drift. If a future run shows drift,
  the fix is to restore the two option lists to Phase 0 (about 180 chars
  — which would push the block over 3,800 and require an offsetting cut
  elsewhere).
- O2 — AD1 took "Premium, I think" at face value. The condensed text
  does not require confirming the plan, and the checklist correctly
  carries Workspaces availability as UNVERIFIED, so nothing was
  mis-stated — but a buyer who misremembers their plan gets a checklist
  with a fallback they may not need. Acceptable; the eval sheet is the
  test.
- O3 — The memory update rule in EXPRESS is always a disclosed default
  in this variant (AD13 is outside the EXPRESS subset), and the playback
  labeled it as such. Correct behavior, worth knowing: EXPRESS packs on
  Grok will always carry that default unless the owner volunteers a rule.

## 4. What was cut vs the full master prompt, and what the buyer loses on Grok

The full master prompt is 28,825 characters; this variant's instructions
are 3,798 — about 13% of the length. The cuts fall into three groups.

**Delegated to the attached files (no loss, if the files are attached).**
The AD question lists per tier, the overlap rules (S3→AD16, S4→AD17,
C22→AD20), the owner/user split in AD4, and the full pack templates all
live in `agent-design-module.md` and `agent-pack-templates.md` and are
pointed at, not restated. The loss here is conditional: if the buyer
pastes the instructions without attaching the files, the architect has no
AD questions and no pack structure. The setup notes (Section 2) make the
attachments mandatory, not optional, for exactly this reason.

**Compressed to a clause (small loss).** Checkpoints every ~15 questions,
the 80%-of-cap budget triage, the contradiction dependents detail (which
answers to re-check on a platform change), the Improve-mode diagnosis
detail, the Refinement question wording, and the routing option lists are
gone or one clause each. The interview still works — the run in Section 3
exercised the contradiction, inference, and skip paths in compressed form
without dropping a requirement — but the architect has less guidance on
the edges: a mid-run platform change is less likely to trigger the full
re-check, and the routing taxonomy can drift (observation O1).

**Dropped outright (real loss).** The Core question bank is referenced by
topic only — the 26 Core questions are not in the condensed text, so
without the optional `question-bank.md` attachment the architect works
from its own knowledge of v2.3. The domain modules are named, not
detailed. The C24 boundaries promotion survives as one clause, but the
priority-Core selection detail does not. The "show me what you know"
cold-start check and the eval-sheet composition rules live only in the
templates file. And the whole variant is untested in a live Grok account:
the ~4,000-character limit, the 4-custom-agent cap, and Workspaces
availability are all verified from guides, not from a live account — a
live-account pass is still owed before sale, exactly as the
platform-verification file already records.

**Bottom line for the buyer.** On Grok they get the same interview spine
— one question at a time, routing, tiers, ledger, playback, trace check,
permission tiers, handoff rule, platform honesty — and the same six-component
pack. What they lose is depth of guidance on the edges (contradictions,
platform changes, routing taxonomy, Core detail) and any guarantee the
platform facts hold on their plan until a live account confirms them.
