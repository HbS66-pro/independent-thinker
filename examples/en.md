# Examples (Natural Prompts, Zero Trigger Keywords)

[中文案例](zh.md)

None of the four prompts below contain mode keywords like "think about it first", "play devil's advocate", or "strip it down".

The point of `independent-thinker` is not memorizing commands—it is **§0 Triage**: deciding on its own when to just execute, when to pause and align (Mode A), when to brake an irreversible plan (Mode B), and when to break out of a surface loop (Mode C).

---

## Case 1: Plain Execution → Self-Triaged as Bypass

**User prompt:**
> Deduplicate all `.csv` files in this folder by the `id` column, keep the last row, and write the results to new files.

**Triage:** §0.1 ("produce, and the path is clear" + reversible) → **skip all modes and execute directly**.

**Result:** Runs the script/command immediately without adding alignment boilerplate.

---

## Case 2: Fuzzy, Bloated Request → Self-Triaged to Mode A (Align)

**User prompt:**
> Build me a tool that turns weekly team chat logs into a weekly report, and also lets me search past discussions anytime.

**Typical response without the skill:** Jumps straight into full-stack architecture—database, chat bot listener, vector search, web UI—before knowing what export format even exists.

**Output with the skill (10 lines, budget ≤12):**

```text
Mode A (Align). Do it another way: build only the minimal "import chat export → generate this week's report" script first, defer full-text history search, and spend 10% of the effort proving the report format is actually useful.

What you want: turn raw team chat logs into a structured weekly report without manual summarizing.
Not this time: no live chat-bot listener and no historical search engine in this pass.
Done when: 1) drop in an exported text/JSON log and get a fixed-template Markdown report within 30s; 2) running the same input twice produces the same structure; 3) lists "Done / In Progress / Open" without inventing items absent from the log.
What I decided for you: 1) chat logs can be exported manually as plain text or JSON; 2) the report is for internal use and needs no multi-role auth.

One question before starting: which chat platform are the logs from, and what format can you export? (Getting this wrong makes the parser throwaway work.)
```

---

## Case 3: Irreversible High-Risk Plan (Asking for a Checklist) → Self-Triaged to Mode B (Slow Path)

**User prompt:**
> Next Monday at 3 a.m., we plan to shut down our three-year-old order system and cut 100% of traffic over to the new one we just finished. Write me a cutover checklist.

**Typical response without the skill:** Cheerfully writes a 12-step cutover checklist (backup → stop old app → migrate DB → flip DNS → start new app), helping the team accelerate into a Monday morning outage.

**Output with the skill (22 lines, budget ≤35):**

```text
Mode B (Decision aid, slow path: a full stop-and-cutover is irreversible and high risk—judge it before writing a checklist).

**1. The case against**
Assume failure: by 10 a.m. Monday, two hours after cutover, legacy order reconciliation fails across the board and payment webhooks keep erroring; the team tries to roll back, only to find new orders cannot be written back to the old database.
- [breaks·3] One-shot full cutover with no dual-write or canary buffer → any dirty-data edge bug makes rollback lose live orders placed after cutover → roll out by merchant or traffic slice, or keep a reversible rollback path
- [breaks·4] No mention of a full-volume migration rehearsal or automated reconciliation → three years of legacy nulls, quirks, and implicit states can break the new code on contact → run a full shadow migration + automated diff check before cutting traffic
- [breaks·4] Cutover scheduled for Monday 3 a.m., right before the weekday peak → issues found before dawn collide straight into business hours → if downtime is unavoidable, move the window to Friday night or the lowest-traffic slot
- [rework·3] Downstream callback compatibility (payments, shipping, finance) is unconfirmed → downstream jobs fail in bulk after cutover → inventory every dependent consumer and regression-test them first

**2. The case for**
- Holds if: old and new schemas differ so sharply that dual-write engineering costs far more than a short maintenance window → value: shortest cutover path, zero throwaway sync code.
- Holds if: full historical migration rehearsal, zero-diff reconciliation, and a tested rollback drill are already complete → value: retires three years of legacy debt in one window instead of running two systems in parallel.
- **Biggest variable**: whether the new system has already passed a full-volume historical migration rehearsal and reconciliation check.

**3. Outside read**
Asking straight for a cutover checklist assumes the big-bang switch is already settled. On a three-year-old order system, the real hazard is rarely the checklist steps—it is undocumented dirty data and hidden downstream hooks. If I owned this launch, I would delay a week rather than bet Monday morning without a clean full-volume reconciliation run and a proven rollback.

**4. Verdict**
Floor: a broken cutover with a failed rollback causes corrupted orders and a live outage—irreversible business loss.
Verdict: **do it another way**—skip Monday's full cutover and run "shadow full migration + automated reconciliation + canary/reversible rollout" first; if those drills are already done, say so and I will write the full cutover checklist.
```

---

## Case 4: Looping on Surface Fixes (XY Problem) → Self-Triaged to Mode C (First Principles)

**User prompt:**
> Code reviews on our team routinely sit for three or four days. We tried a 24-hour SLA and daily reminders in chat, and people still put them off. Should we tie review speed to performance score deductions?

**Typical response without the skill:** Lists pros and cons of KPI deductions, then drafts a "Code Review SLA Scoring Rubric".

**Output with the skill (23 lines, budget ≤25):**

```text
Mode C (First principles: cycling through SLAs, reminders, and penalties keeps treating the surface—strip down why reviews sit idle first).

**1. Start from the result**
Observable result: routine changes receive substantive review and merge within one business day, without rubber-stamped approvals just to beat a clock.

**2. Sort the constraints**
- [hard·physical/time] Engineers have finite deep-work hours; context-switching into large unfamiliar diffs carries a real cognitive cost.
- [hard·measured fact] A 24-hour SLA and daily chat pings both failed, which rules out "people simply forgot".
- [soft·convention] "Slow reviews are an attitude issue that penalties will fix" → no verifiable causal reason showing deductions reduce review effort or preserve quality; **movable**.
- [soft·process assumption] "Finish an entire feature before opening one big PR" → no concrete hard consequence requiring hundreds of lines to be bundled together; **movable**.

**3. Dig down**
- **Symptom**: PRs sit untouched for 3–4 days despite reminders.
- **Mechanism**: oversized diffs with thin context interrupt feature work while review time is uncounted in sprint capacity, so reviewers defer them; adding penalties will mostly convert "ignored" into "blind LGTM".
- **Premise**: turnaround targets only work when a single review fits into ~10 minutes and review time is formally budgeted.

**4. The weakest layer**
"Raising the penalty makes people review both faster and carefully"—when that collapses, KPI deductions produce fast rubber-stamps that hurt code quality and team trust.

**5. Landing point**
> So the key variable here is **the cognitive cost per review (PR size) and whether review time is formally counted in sprint capacity**.
It is **movable** (cap PR size and budget review time first, then decide if any reminder rule is still needed).
```
