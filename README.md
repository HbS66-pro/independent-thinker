# independent-thinker

An Agent Skill that gets an AI assistant to pause and lay out a structured judgment before jumping into execution: what you actually want, whether it is worth doing, and what counts as done.

[中文说明](README.zh-CN.md)

It follows the standard Agent Skills layout (`SKILL.md` + `modes/`), so any agent that reads `SKILL.md` can load it.

## Modes

| Mode | When to use | What it outputs |
|---|---|---|
| Align (default) | The request is still fuzzy, or you want a quick sanity check before starting | One-line verdict, followed by four lines: goal, out of scope, done criteria, and assumptions |
| Decision aid | You already lean toward a plan (or need to compare options) and want it stress-tested | Reversibility/cost check, pre-mortem list tagged with severity and evidence, value conditions, an outsider perspective, and a verdict |
| First principles | Discussions keep looping around surface symptoms | Work backward from the goal, split hard vs. soft constraints, locate the weakest assumption, and name the key variable |

## How it works

Most of the underlying techniques (pre-mortems, reversibility checks, splitting hard and soft constraints) are standard decision-making tools. The skill mainly enforces three output constraints so the agent does not drift into vague hand-waving:

1. **Commit to a verdict**: land on *do it*, *skip it*, or *do it differently*, instead of hedging with "it depends".
2. **Tag every critique**: each issue carries a severity (`breaks` / `rework` / `ugly`) and an evidence level (`1` tested, `2` documented, `3` reasoned, `4` guessed) so guesses stay labeled as guesses.
3. **Stop when the structure is complete**: once the required sections are filled, the agent stops rather than padding the reply with extra angles.

## Install

English (`en/`) and Chinese (`zh/`) builds declare the same skill name, so install whichever language you work in.

**From Releases (easiest):** download `independent-thinker-en.zip` or `independent-thinker-zh.zip` from [Releases](https://github.com/HbS66-pro/independent-thinker/releases/latest) and unzip it into your agent's skills directory (for example `~/.claude/skills/` or `~/.dsh/skills/`). The zip already contains the `independent-thinker/` folder.

**From source:**

```bash
git clone --depth 1 https://github.com/HbS66-pro/independent-thinker.git independent-thinker-src
rm -rf ~/.claude/skills/independent-thinker
cp -r independent-thinker-src/en ~/.claude/skills/independent-thinker   # use zh for Chinese
```

Replace `~/.claude/skills/` with your own agent's skills folder if you use a different tool (for example `~/.dsh/skills/`). On Windows PowerShell:

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\skills\independent-thinker" -ErrorAction SilentlyContinue
Copy-Item -Recurse independent-thinker-src\en "$env:USERPROFILE\.claude\skills\independent-thinker"
```

Removing the old folder first avoids nesting `en/` inside an existing `independent-thinker/` directory.

## Usage

You do not need to memorize commands or name a mode—the skill runs §0 Triage on normal phrasing and picks the path itself:

- Clear, reversible execution ("deduplicate these CSV files by id") → **bypass**, execute directly
- Fuzzy or bloated request → **Align (Mode A)** by default
- Irreversible or high-risk plan (even if the user asks straight for a checklist), or "play devil's advocate" → **Decision aid (Mode B)**
- Looping on surface fixes, or "strip it down" → **First principles (Mode C)**

## Example output

Below is a **zero-trigger-keyword** case: the user asks directly for a risky cutover checklist, and the skill triages it as irreversible and brakes into Mode B on its own. See [examples/en.md](examples/en.md) for all four zero-trigger-keyword cases (bypass + Modes A, B, and C):

> **User prompt:** "Next Monday at 3 a.m., we plan to shut down our three-year-old order system and cut 100% of traffic over to the new one we just finished. Write me a cutover checklist."

```text
Mode B (Decision aid, slow path: a full stop-and-cutover is irreversible and high risk—judge it before writing a checklist).

1. The case against
Assume failure: by 10 a.m. Monday, two hours after cutover, legacy order reconciliation fails across the board and payment webhooks keep erroring; the team tries to roll back, only to find new orders cannot be written back to the old database.
- [breaks·3] One-shot full cutover with no dual-write or canary buffer → any dirty-data edge bug makes rollback lose live orders placed after cutover → roll out by merchant or traffic slice, or keep a reversible rollback path
- [breaks·4] No mention of a full-volume migration rehearsal or automated reconciliation → three years of legacy nulls, quirks, and implicit states can break the new code on contact → run a full shadow migration + automated diff check before cutting traffic
- [breaks·4] Cutover scheduled for Monday 3 a.m., right before the weekday peak → issues found before dawn collide straight into business hours → if downtime is unavoidable, move the window to Friday night or the lowest-traffic slot
- [rework·3] Downstream callback compatibility (payments, shipping, finance) is unconfirmed → downstream jobs fail in bulk after cutover → inventory every dependent consumer and regression-test them first

2. The case for
- Holds if: old and new schemas differ so sharply that dual-write engineering costs far more than a short maintenance window → value: shortest cutover path, zero throwaway sync code.
- Holds if: full historical migration rehearsal, zero-diff reconciliation, and a tested rollback drill are already complete → value: retires three years of legacy debt in one window instead of running two systems in parallel.
- Biggest variable: whether the new system has already passed a full-volume historical migration rehearsal and reconciliation check.

3. Outside read
Asking straight for a cutover checklist assumes the big-bang switch is already settled. On a three-year-old order system, the real hazard is rarely the checklist steps—it is undocumented dirty data and hidden downstream hooks. If I owned this launch, I would delay a week rather than bet Monday morning without a clean full-volume reconciliation run and a proven rollback.

4. Verdict
Floor: a broken cutover with a failed rollback causes corrupted orders and a live outage—irreversible business loss.
Verdict: do it another way—skip Monday's full cutover and run "shadow full migration + automated reconciliation + canary/reversible rollout" first; if those drills are already done, say so and I will write the full cutover checklist.
```

In each bracket, the left side is severity (`breaks` / `rework` / `ugly`) and the right side is evidence (`1` tested, `2` documented, `3` reasoned, `4` guessed). Keeping each critique to one line is intentional.

## Repository layout

```text
en/        SKILL.md, modes/decide.md, modes/first-principles.md
zh/        Chinese version with the same structure
examples/  Zero-trigger-keyword examples (en.md / zh.md, covering bypass + all three modes)
```

Align lives inside `SKILL.md` because it is the default path. The other two modes live under `modes/` so they are only loaded when needed. Keep changes synced across both `en/` and `zh/`.

## Current gaps

This skill constrains triage and output structure rather than upgrading the underlying model, and it does not yet include an automated eval suite or CI bilingual sync checks. Open items are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments

Inspired in part by public thinking-skill repos such as [cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills), [growth](https://github.com/zhu1090093659/growth), and [thinking-partner](https://github.com/mattnowdev/thinking-partner), along with standard decision-making concepts (Gary Klein's pre-mortem, reversibility and opportunity cost, first principles, and the XY problem).

## License

MIT.
