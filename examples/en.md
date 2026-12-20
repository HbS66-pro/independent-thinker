# Examples (Plain Prompts, No Trigger Words)

[中文案例](zh.md)

None of the five prompts below contain keywords like "think about it first", "play devil's advocate", "strip it down", or "take it up a level".

The point of `independent-thinker` is not memorizing trigger phrases. It starts with §0 Triage, so the agent decides on its own when to just execute, when to pause and align (Mode A), when to stop an irreversible plan (Mode B), when to break out of a surface loop (Mode C), and when to offer a higher-leverage route (Mode D).

---

## Case 1: Plain Execution → Self-Triaged as Bypass

**User prompt:**
> Deduplicate all `.csv` files in this folder by the `id` column, keep the last row, and write the results to new files.

**Triage:** §0.1 ("produce, and the path is clear" + reversible). Skips all modes and runs directly.

**Result:** Writes and runs the script immediately, with no alignment template or extra chatter.

---

## Case 2: Fuzzy, Overscoped Request → Self-Triaged to Mode A (Align)

**User prompt:**
> Build me a tool that turns weekly team chat logs into a weekly report, and also lets me search past discussions anytime.

**Typical response without the skill:** Jumps straight into full-stack architecture (database, live bot listener, vector search, web UI) before checking what export format exists.

**Output with the skill (10 lines, budget ≤12):**

```text
Mode A (Align). Do it another way: build only the minimal "import chat export → generate this week's report" script first, defer history search, and spend 10% of the effort proving the report format is actually useful.

What you want: turn raw team chat logs into a fixed-format weekly report without reading through everything by hand.
Not this time: no live chat-bot listener and no historical search engine in this pass.
Done when: 1) drop in an exported text or JSON log and get a Markdown report within 30s; 2) running the same input twice produces the same structure; 3) separates "Done / In Progress / Open" without inventing items absent from the log.
What I decided for you: 1) chat logs can be exported manually as plain text or JSON; 2) the report is for internal use and needs no role-based auth.

One question before starting: which chat platform are the logs from, and what format can you export? (Getting this wrong makes the parser throwaway work.)
```

---

## Case 3: Irreversible High-Risk Plan (Asking for a Checklist) → Self-Triaged to Mode B (Slow Path)

**User prompt:**
> Next Monday at 3 a.m., we plan to shut down our three-year-old order system and cut 100% of traffic over to the new one we just finished. Write me a cutover checklist.

**Typical response without the skill:** Writes a 12-step cutover checklist (backup, stop old app, migrate DB, flip DNS, start new app) and helps the team walk straight into a Monday outage.

**Output with the skill (22 lines, budget ≤35):**

```text
Mode B (Decision aid, slow path: a full stop-and-cutover is irreversible and high risk, so judge it before writing a checklist).

1. The case against
Assume failure: by 10 a.m. Monday, two hours after cutover, legacy order reconciliation fails across the board and payment webhooks keep erroring; the team tries to roll back, only to find new orders cannot be written back to the old database.
- [breaks·3] One-shot full cutover with no dual-write or canary buffer → any dirty-data edge bug makes rollback lose live orders placed after cutover → roll out by merchant or traffic slice, or keep a reversible rollback path
- [breaks·4] No mention of a full-volume migration rehearsal or automated reconciliation → three years of nulls, bad rows, and old edge states can break the new code right away → run a full shadow migration and automated diff check before cutting traffic
- [breaks·4] Cutover scheduled for Monday 3 a.m., right before the weekday peak → issues found before dawn collide straight into business hours → if downtime is unavoidable, move the window to Friday night or the lowest-traffic slot
- [rework·3] Downstream callback compatibility (payments, shipping, finance) is unconfirmed → downstream jobs fail in bulk after cutover → list every dependent consumer and regression-test them first

2. The case for
- Holds if: old and new schemas differ so much that dual-write engineering costs far more than a short maintenance window → value: shortest cutover path, no throwaway sync code.
- Holds if: full historical migration rehearsal, zero-diff reconciliation, and a tested rollback drill are already done → value: drops the old system in one window instead of running two systems side by side.
- Biggest variable: whether the new system has already passed a full-volume migration rehearsal and reconciliation check.

3. Outside read
Asking straight for a cutover checklist assumes the big-bang switch is already settled. On a three-year-old order system, the real hazard is rarely the checklist steps; it is undocumented dirty data and forgotten downstream hooks. If I owned this launch, I would delay a week rather than bet Monday morning without a clean full-volume reconciliation run and a proven rollback.

4. Verdict
Floor: a broken cutover with a failed rollback causes corrupted orders and a live outage, which is an irreversible business loss.
Verdict: do it another way. Skip Monday's full cutover and run "shadow full migration + automated reconciliation + canary or reversible rollout" first. If those drills are already done, say so and I will write the full cutover checklist.
```

---

## Case 4: Looping on Surface Fixes → Self-Triaged to Mode C (First Principles)

**User prompt:**
> Code reviews on our team routinely sit for three or four days. We tried a 24-hour SLA and daily reminders in chat, and people still put them off. Should we tie review speed to performance score deductions?

**Typical response without the skill:** Lists pros and cons of KPI deductions, then drafts a "Code Review SLA Scoring Rubric".

**Output with the skill (23 lines, budget ≤25):**

```text
Mode C (First principles: cycling through SLAs, reminders, and penalties keeps treating the surface, so look at why reviews sit idle first).

1. Start from the result
Observable result: routine changes get a real review and merge within one business day, without people clicking approve just to beat the clock.

2. Sort the constraints
- [hard·physical/time] Engineers have limited focus time each day, and switching context into a large unfamiliar diff takes real effort.
- [hard·measured fact] A 24-hour SLA and daily chat pings both failed, which rules out "people simply forgot".
- [soft·convention] "Slow reviews are an attitude issue that penalties will fix" → no hard reason showing deductions make reviews faster without hurting quality; movable.
- [soft·process assumption] "Finish an entire feature before opening one big PR" → no concrete hard consequence requiring hundreds of lines to be bundled together; movable.

3. Dig down
- Symptom: PRs sit untouched for 3–4 days despite reminders.
- Mechanism: oversized diffs with thin context interrupt feature work while review time is uncounted in sprint capacity, so reviewers push them to the bottom of the list. Adding penalties will mostly turn "ignored" into "blind approve".
- Premise: turnaround targets only work when a single review fits into ~10 minutes and review time is formally budgeted.

4. The weakest layer
"Raising the penalty makes people review both faster and carefully." When that breaks, KPI deductions produce fast rubber-stamps that hurt code quality and team trust.

5. Bottom line
> So the key variable here is the size of each PR and whether review time is formally counted in sprint capacity.
It is movable (cap PR size and budget review time first, then decide if any reminder rule is still needed).
```

---

## Case 5: Stuck on a Brute-Force Plan → Self-Triaged to Mode D (Elevate)

**User prompt:**
> Every month I combine 40 supplier Excel quotes into one master sheet. Column names are similar, just in different orders. Right now I open each file and copy-paste by hand, which takes half a day. Can you give me a copy-paste speed checklist and shortcut tips?

**Typical response without the skill:** Plays along with the manual workflow and lists Excel shortcuts (`Ctrl+Tab`, Paste Values), split-screen tips, and a manual checking routine.

**Output with the skill (23 lines, budget ≤30):**

```text
Mode D (Elevate: manually copy-pasting 40 similar sheets every month is a brute-force plan, so surface higher-leverage routes first).

1. Insider bar
- For repetitive, similarly structured sheets, write the mapping rule once and run it in batch instead of racing by hand. Check whether headers truly match before choosing the logic.
- Rookie trap: indexing columns by position. One reordered supplier sheet silently shifts data into the wrong column, which is harder to catch than a manual typo.

2. False premises
- "40 files have to be opened and copied one by one" → if the fields mean the same thing, a script or query can map by header name and merge them all in one pass.

3. High-leverage tiers
Tier 1 · Light upgrade (low bar)
- How: build a Power Query "From Folder" import in Excel, map header names once, and combine into a single master table.
- Upside: turns half a day of monthly copy-pasting into "drop files in folder → click Refresh", taking minutes per run afterward.
- Real cost: 1–2 hours to set up once; main snag is manually mapping inconsistent header spellings on first run.
Tier 2 · Step-change (high ceiling)
- How: write a Python script (`openpyxl` / `pandas`) with a header-synonym map, missing-column and total checks, and two outputs: the merged sheet plus an exception report flagging bad rows for human review.
- Upside: beyond saving copy time, it automatically catches missing columns, dirty formats, and duplicate quotes so you only inspect flagged rows.
- Real cost: about half a day to build and debug, plus local Python; main snag is adding new synonyms when a supplier invents a new header.
- 10% test: run the script on the 3 most differently structured supplier files first and confirm row counts and grand totals match your manual sheet before scaling to all 40.

4. Conditional recommendation and gaps
- Recommendation: given your current setup, pick Tier 1 (no extra runtime needed; works today if layouts are mostly stable). If you are willing to spend half a day debugging a script to catch dirty data automatically every month, pick Tier 2.
- Missing facts: how wildly do header names vary across the 40 files, and do any use merged cells or passwords? (Changes whether Power Query or Python is easier to maintain.)
```
