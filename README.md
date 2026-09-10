# The Struggle Probe
### Does your team still understand its own code? Find out in 40 minutes.

Your team merged a pile of PRs last month. Here's an uncomfortable question: **how many of them could their own authors still explain?** Not re-read and reverse-engineer — *explain*. I ran this check on my team. I pre-registered my predictions. I was wrong twice — and the misses taught me more than the hits.

From the KCDC 2026 talk **"How My Team Got Worse With AI: The Hidden Tax of Generated Code"** — [Fer Cargnelutti](https://www.linkedin.com/in/pablofernandocargnelutti/?locale=en-US), Tech Lead & University Lecturer.
> 📽️ [**Presentation**](kcdc2026.pdf). Slides reviewed during the conference.

> 📋 [**Ready-to-use template:**](https://docs.google.com/spreadsheets/d/1a3CLKokOLIREiiGd_CczvPNotJecJYDC/copy). PR log, sealed-prediction sheet, interview tabs, scoreboard. Zero setup.

---

## What you walk away with

By the end you'll know four things about your team that no dashboard shows:

| You'll learn | Why it matters |
|---|---|
| Your **real bus factor** on AI-heavy code | The code exists; does anyone hold its theory? |
| Where **false confidence** lives | Code the team vouches for (7/10 trust) but cannot explain |
| What actually drives retention on *your* team | Struggle? Incidents? Authorship? You'll see it in the answers |
| A **dated baseline** | Re-run it quarterly; watch the drift instead of guessing |

**The cost, honestly:**

| Step | Your time | Where |
|---|---|---|
| Pick the PRs | 10 min | Solo |
| Seal your predictions | 10 min | Solo |
| Interviews | 15–20 min per dev | Inside 1:1s you already have |
| Score it | 10 min | Solo |

~40 minutes of new calendar time. The 1:1s were already there.

## The five steps
> **1 · Pick 2 PRs per dev** ─→ **2 · Seal your predictions** ─→ **3 · Live interviews** ─→ **4 · Score vs the sheet** ─→ **5 · Read the patterns**

### 1 — Pick the PRs (10 min)
Two PRs per developer, **authored by them**: one **older, low-AI** (~6–8 months, mostly hand-written) and one **recent, AI-heavy** (~2–4 weeks). Match them roughly on size and domain. Log the facts — this table is your answer when someone asks whether the comparison was fair:

| Developer | PR type | Age | Domain | Size | Task type | Prod pain? | Touched since? | Est. AI% |
|---|---|---|---|---|---|---|---|---|
| Dev A | Older, low-AI | | | | | | | |
| Dev A | Recent, AI-heavy | | | | | | | |
| … | | | | | | | | |

### 2 — Seal your predictions (10 min, non-negotiable)
Before the first conversation, write what you expect **per question, for both PR types**. Date it. Never edit it after — use a Google Sheet and let version history be your seal. *The prediction sheet is the difference between evidence and confirmation bias with extra steps.*

| Question | Prediction — older, low-AI PR | Prediction — recent, AI-heavy PR |
|---|---|---|
| Do you remember this PR? | | |
| What did it do? | | |
| How did it work? | | |
| How much of it was AI-generated? | | |
| Trust this code, 1–10? | | |
| Could you diagnose it without opening it? | | |
| Do you know which file a change goes in? | | |

### 3 — The interviews (15–20 min per dev, inside a normal 1:1)
**Live and verbal — never an async form.** (An async form will be answered by the same tool that wrote the code. Yes, really. That's finding zero.) Comprehension questions come **before** any mention of AI. Capture verbatim quotes — they're the gold. Frame it as a bus-factor drill: blameless, about the system, never the person.

Ask **in this order**, for each PR:
1. Do you remember this PR?
2. What did it do?
3. How did it work?
4. How much of it was AI-generated? *(the reveal — always after 1–3)*
5. How much do you trust this code, 1–10?
6. If it's broken in production, could you diagnose it without opening it?
7. If a change were needed, do you know which file it goes in?

### 4 — Score against the sheet, not your memory
Question by question, versus your sealed predictions. Memory is a narrative device; the sheet is the record. Your misses are the findings.

### 5 — Read the patterns

**What I found on my team (n=3 — a probe, not a proof):**

| | 8-month manual PR | 3-week AI-heavy PR |
|---|---|---|
| Recall | "Step by step, without looking at the screen" | "Only recognized the branch name" |
| Comprehension | Full walkthrough | ~40% after minutes of reading |
| Trust | 8–9 / 10 | 5–7 / 10 |

Three patterns to look for in yours:

- **The collapse** — recent AI-heavy code recalled *worse* than months-old manual code, despite the recency advantage. That's the tax.
- **The two curves** — trust drops politely (8→6) while comprehension falls off a cliff (walkthrough→fragments). The gap between those curves is **false confidence**: code the team vouches for but cannot explain. My sealed sheet predicted trust would crash to 3–4. It didn't. That miss *was* the finding.
- **The exception that explains it** — a well-remembered AI-heavy PR usually hides a fight: a production incident, a hard debug, a revisit. **Struggle manufactures understanding; generation skips it.** Even inside those PRs, the fog sits exactly on the parts the AI structured.

## What to do about it — friction engineering

The findings point one direction: stop removing all friction — **choose it**. Remove the friction that produces nothing; keep the friction that manufactures judgment.

1. **The one-minute rule** — nobody approves a PR they can't explain in under a minute, including why this approach is acceptable.
2. **Architectural audits** — review the theory, not the syntax: "walk me through *why*," not "does it run."
3. **Manual design first** — write the conceptual HOW by hand (algorithm, contract, sequence); delegate the construction. Keep authorship, outsource typing.
4. **Real WIP limits** — the one-question kanban audit: "What's our WIP limit?" No answer = no kanban, just a board. Finite capacity is what makes prioritization exist.
5. **Treat the harness as team infrastructure** — specs, rules, hooks: versioned, reviewed, maintained like code. Necessary — never a substitute for a human holding the theory.

Then re-run the probe next quarter. Baselines beat vibes.

## Rules of decency

A diagnostic, never a performance review. Reveal the AI-vs-manual contrast only in the debrief. Sharing anything beyond the team requires explicit consent — and on a small team, showing people their slide before you present it is the only anonymization that counts.

---
