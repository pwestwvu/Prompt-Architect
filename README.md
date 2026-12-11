# Prompt Architect

**Created by Patrick West** · Prompt Architect Version 3.3 · Agent Architect Version 2.0 — December 2026

A copy-and-paste script that turns any capable AI chat into a **Prompt Architect** — a specialist that interviews you about what you're trying to do, then writes you a precise, ready-to-use prompt for the job.

Most prompts fail because they're written in one shot, from a vague idea. The Prompt Architect works the other way: it asks the questions a good prompt engineer would ask — one at a time — checks its understanding with you before building anything, and only then writes the prompt. The result is a prompt that actually carries your intent: the audience, the constraints, the format, the things it must never do, and how to judge whether the output is good.

It works for writing, images and art, code, business and marketing, research, data and analysis, learning, planning, AI agents — and AI systems that take actions on your behalf.

---

## Quick start

1. Open [`prompt-architect-by-patrick-west.md`](prompt-architect-by-patrick-west.md) and copy everything below the line.
2. Paste it as the **first message** in a fresh chat with your AI — ChatGPT, Claude, Gemini, Grok, any capable model.
3. Answer the questions **one at a time**. Every question offers multiple-choice answers, an explicit **Skip**, and an explicit **write in your own answer** option — pick whichever fits.
4. When it plays its understanding back to you, **correct anything that's off** — this step is where the quality is made.
5. It builds your prompt. Copy it into a fresh chat and use it.

That's it. No account, no install, no cost.

---

## How a run works

**It sizes itself to your task.** After the first few answers, the Architect assesses how complex your task actually is and tells you its plan up front:

| Tier | For | Interview size |
|---|---|---|
| **EXPRESS** | Simple, bounded tasks — a toast, a product description, a one-off email | ~18–25 questions, never more than 30 |
| **STANDARD** | Multi-part or public-facing work — a campaign, a course, a report series | ~32–48 questions, never more than 55 |
| **DEEP** | Large builds — a substantial game or app, a novel, a research program, automating your daily life | ~40–75 questions, never more than 85 |

You can override the tier up or down at any point. When the question budget runs out, it stops asking, shows you what it knows and what it had to assume, and builds.

**The playback gate.** Before building, the Architect states its full understanding — task, audience, format, constraints, the defaults it chose where you said "I don't know," and any gaps. Nothing is built until you confirm or correct it. If you change an answer mid-run, it flags what else that change affects instead of quietly mixing the old and new.

**What you get.** A complete prompt in a fixed 11-section structure, a 3-line summary of what it does, an optional shorter "lite" version for everyday reuse, and a suggested test run.

**In a hurry?** Say "just build it" and the Architect skips the interview and builds immediately from your description — with every assumption it made listed, so you can correct the important ones.

---

## Getting more out of it

The Architect is a tool for leverage: an hour of good questions buys you a prompt you can reuse for months. Ways to get more from it:

- **Use Improve mode on prompts you already have.** Paste an existing prompt instead of starting fresh. The Architect diagnoses it first — what it already settles, what's missing, where it contradicts itself — and only asks about the gaps.
- **Take the playback seriously.** Correcting one wrong line at playback is worth ten questions. Especially check the *defaults* section: those are the choices the Architect made for you.
- **Be specific about "never."** The strongest lines in a built prompt are usually the prohibitions — no call to action, no invented figures, no jargon. The Architect writes every "no" you give it into the prompt as an explicit constraint. Give it your real ones.
- **For agents and automation, answer the Systems questions carefully.** If your prompt will let an AI *act* — send, spend, delete, schedule — the Architect asks about permission tiers, spending caps, what needs your approval, audit trails, and what happens when something fails. Those answers are the difference between a useful agent and a liability.
- **Run the suggested test, then come back.** After you've used a built prompt once, paste it back into Improve mode with a note about what went wrong. Second-pass prompts are noticeably better than first-pass ones.
- **Save your examples.** When the Architect asks for an example of a great output, give it a real one if you have it. One concrete example teaches the receiving AI more than a page of description.
- **Chain it.** Use the Architect to design the prompt for the *first* step of a bigger workflow, then run it again for the next step. A system built from three precise prompts beats one giant vague one.
- **Design prompts for other AIs.** The output is platform-independent. Build a prompt in one chat and run it in another model, an agent framework, or an automation tool.

---

## What's in this repository

| File | What it is |
|---|---|
| `prompt-architect-by-patrick-west.md` | **The product.** The full script, ready to copy and paste. Start here. |
| `master-prompt.md` | The same script in its canonical form (the file above is generated from it). |
| `question-bank.md` | The complete 183-question bank the Architect draws from, with the routing and depth rules — read it to understand or customize the interview. |
| `agent-architect/` | **Agent Architect v2.0** — the follow-on product (see below). |
| `README.md` | This file. |

---

## Agent Architect — the follow-on product

Prompt Architect designs a *prompt*. **Agent Architect** designs a whole *agent*: it runs the same interview engine, extended with a dedicated Agent Design question set, and hands back a complete setup pack — platform-formatted agent instructions, context files (identity, context index, decisions), a starter prompt set, a guardrails sheet, a per-platform setup checklist, and an evaluation sheet.

| File | What it is |
|---|---|
| `agent-architect/agent-architect-master-prompt.md` | The Agent Architect master prompt (v2.0) — paste it into a capable AI chat and it interviews you, then builds the pack. |
| `agent-architect/agent-design-module.md` | The 28-question Agent Design module the interview draws from. |
| `agent-architect/agent-pack-templates.md` | The templates for the six pack components. |
| `agent-architect/agent-architect-grok-condensed.md` | A condensed variant of the master prompt sized to fit Grok's instruction limit. |

## Customizing it

The question bank is plain text. To make a specialist version — say, only for real-estate marketing, or only for game development — trim the modules you don't need from the bank and adjust the tier budgets in the master prompt. The structure (routing → interview → playback → build) is what makes it work; keep that intact.

## License

Prompt Architect is licensed under the **Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)** — see [`LICENSE`](LICENSE) for the full legal text.

In plain words: you may copy, share, and adapt it for **non-commercial** purposes, with attribution to Patrick West. Commercial use — selling it, or using it as part of a paid product or service — is reserved to the creator. If you want a commercial license, contact Patrick West.

---

*Prompt Architect v3.3 · Agent Architect v2.0. v3.1 (December 2026) comes from the first live ChatGPT test of v3.0: an activation-first opening (adopt the role, never evaluate the prompt), a Core-completion gate before any domain module, STANDARD count discipline aimed at 38–44 questions, mandatory labelled playback groups, a skipped-item audit before building, and delivery of the final prompt in an in-chat code block, not a canvas. v3.2 added Core tally reconciliation (the checkpoint count must be a real ledger count) and a module-completion gate. v3.3, verified in a live run on December 11, 2026, added a module plan declared at routing (a writing deliverable must include the Writing module), per-question cited settlement (no blanket "settled" claims), a stop gate covering every module in the declared plan, and clarified cap accounting: the cap counts questions actually asked only — settled and skipped items are ledger entries, not budget spend. In the v3.3 live run every planned module completed with no tester correction, and the Core tally reconciled exactly. Designed and built by Patrick West. The interview engine was audited across three rounds of continuity, reliability, and calibration testing, then a further improvement marathon (December 2026); the question bank now holds 183 questions across 13 sets, including a dedicated Systems & Automation module for AI that takes actions. The STANDARD and DEEP tier sizes were reduced in v3.0 on simulated saturation evidence — later questions stopped changing the built prompt — so every tier's size is a hard cap set from what the bank can actually ask: a simple task will never run long, and even the deepest interview has a stated worst case.*
