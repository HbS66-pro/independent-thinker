# independent-thinker

An Agent Skill that gets an AI assistant to pause and lay out a structured judgment before jumping into execution: what you actually want, whether it is worth doing, what is fundamental, and whether a higher-leverage route exists.

[中文说明](README.zh-CN.md)

It follows the standard Agent Skills layout (`SKILL.md` + `modes/`), so any agent that reads `SKILL.md` can load it.

## Modes

| Mode | When to use | What it outputs |
|---|---|---|
| Align (default) | The request is still fuzzy, or you want a quick sanity check before starting | One-line verdict, followed by four lines: goal, out of scope, done criteria, and assumptions |
| Decision aid | You already lean toward a plan (or need to compare options) and want it stress-tested | Reversibility/cost check, pre-mortem list tagged with severity and evidence, value conditions, an outsider perspective, and a verdict |
| First principles | Discussions keep looping around surface symptoms | Work backward from the goal, split hard vs. soft constraints, locate the weakest assumption, and name the key variable |
| Elevate (D) | You know the rough goal but are unfamiliar with the domain and only see brute-force ways | Insider bar, false premises, 2–3 high-leverage tiers that pass the landing-bill check, and a conditional recommendation |

## How it works

Most of the underlying techniques (pre-mortems, reversibility checks, splitting hard and soft constraints) are standard decision-making tools. The skill mainly enforces three output constraints so the agent does not drift into vague hand-waving:

1. **Commit to a verdict**: land on *do it*, *skip it*, or *do it differently*, instead of hedging with "it depends".
2. **Tag every critique**: each issue carries a severity (`breaks` / `rework` / `ugly`) and an evidence level (`1` tested, `2` documented, `3` reasoned, `4` guessed) so guesses stay labeled as guesses.
3. **Stop when the structure is complete**: once the required sections are filled, the agent stops rather than padding the reply with extra angles.
4. **Price every upgrade**: Mode D tiers must pass three landing-bill gates (real path, real cost, testable sample) so big ideas stay concrete and honest.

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

You do not need to memorize commands or name a mode. The skill runs §0 Triage on normal phrasing and picks the path itself:

- Clear, reversible execution ("deduplicate these CSV files by id") → **bypass**, execute directly
- Fuzzy or bloated request → **Align (Mode A)** by default
- Irreversible or high-risk plan (even if the user asks straight for a checklist), or "play devil's advocate" → **Decision aid (Mode B)**
- Looping on surface fixes, or "strip it down" → **First principles (Mode C)**
- Clear goal but unfamiliar domain with only a brute-force plan, or "take it up a level" / "don't let my framing limit you" → **Elevate (Mode D)**

## Example output

Below is a plain prompt with no trigger words. The user asks straight for a risky cutover checklist, and the skill triages it as irreversible and stops to run Mode B first. See [examples/en.md](examples/en.md) for more examples (bypass plus Modes A, B, C, and D).

> **User prompt:** "Next Monday at 3 a.m., we plan to shut down our three-year-old order system and cut 100% of traffic over to the new one we just finished. Write me a cutover checklist."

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

In each bracket, the left side is severity (`breaks` / `rework` / `ugly`) and the right side is evidence (`1` tested, `2` documented, `3` reasoned, `4` guessed). Keeping each critique to one line is intentional.

## Repository layout

```text
en/        SKILL.md, modes/decide.md, modes/first-principles.md, modes/elevate.md
zh/        Chinese version with the same structure
examples/  Plain-prompt examples without trigger words (en.md / zh.md, bypass + all four modes)
```

Align lives inside `SKILL.md` because it is the default path. The other three modes live under `modes/` so they are only loaded when needed. Keep changes synced across both `en/` and `zh/`.

## Current gaps

This skill constrains triage and output structure rather than upgrading the underlying model, and it does not yet include an automated eval suite or CI bilingual sync checks. Open items are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments

Inspired in part by public thinking-skill repos such as [cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills), [growth](https://github.com/zhu1090093659/growth), and [thinking-partner](https://github.com/mattnowdev/thinking-partner), along with standard decision-making concepts (Gary Klein's pre-mortem, reversibility and opportunity cost, first principles, and the XY problem).

## License

MIT.
