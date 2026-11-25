# independent-thinker

An Agent Skill that gets an AI assistant to pause and lay out a structured judgment before jumping into execution: what you actually want, whether it is worth doing, and what counts as done.

[中文说明](README.zh-CN.md)

It follows the standard Agent Skills layout (`SKILL.md` + `modes/`), so any agent that reads `SKILL.md` can load it.

## Modes

| Mode | When to use | What it outputs |
|---|---|---|
| Align (default) | The request is still fuzzy, or you want a quick sanity check before starting | One-line verdict, followed by four lines: goal, out of scope, done criteria, and assumptions |
| Decision aid | You already have a plan in mind and want it stress-tested | Reversibility/cost check, pre-mortem list tagged with severity and evidence, value conditions, an outsider perspective, and a verdict |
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
rm -rf ~/.dsh/skills/independent-thinker
cp -r independent-thinker-src/en ~/.dsh/skills/independent-thinker   # use zh for Chinese
```

Replace `~/.dsh/skills/` with your own agent's skills folder if you use a different tool. On Windows PowerShell, use `%USERPROFILE%\.dsh\skills\` (or your agent's path) with `Remove-Item -Recurse -Force` and `Copy-Item -Recurse`. Removing the old folder first avoids nesting `en/` inside an existing `independent-thinker/` directory.

## Usage

Normal phrasing triggers the matching mode:

- "Think about whether this is worth doing" → Align
- "Play devil's advocate on this plan" → Decision aid
- "Break this down from first principles" → First principles

Vague requests fall into Align by default. Plain execution tasks ("copy these files", "fix the indentation", "count the rows") bypass the skill.

## Example output

Below is a shortened illustration of Decision aid format on the question "should I open-source this skill?" (Note: this is a hand-edited format sample; full real-task before/after transcripts are tracked in [ROADMAP.md](ROADMAP.md)):

```text
[breaks·3] No LICENSE -> defaults to all rights reserved, so others cannot legally use it -> add MIT first
[rework·2] No example output -> readers install it without seeing what the format looks like -> add a concrete sample
[ugly·2] Repo name is broad -> hard to find via search -> rely on repo description and topics instead of renaming

Value holds if you actually want a structured pause before coding; useful in a team that argues over wording instead of assumptions.

Outsider view: the checklist looks rigid at first glance, though worst-case cost is just one wasted push.

Downside floor: three days spent, easily reversible.
Verdict: reversible with no fatal blockers -> do it, after adding LICENSE and an example.
```

In each bracket, the left side is severity (`breaks` / `rework` / `ugly`) and the right side is evidence (`1` tested, `2` documented, `3` reasoned, `4` guessed). Keeping each critique to one line is intentional.

## Repository layout

```text
en/    SKILL.md, modes/decide.md, modes/first-principles.md
zh/    Chinese version with the same structure
```

Align lives inside `SKILL.md` because it is the default path. The other two modes live under `modes/` so they are only loaded when needed. Keep changes synced across both `en/` and `zh/`.

## Current gaps

This skill constrains output format rather than upgrading the underlying model, and it does not include an evaluation benchmark yet. Open items (real transcripts, CI sync checks between `en/` and `zh/`) are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments

Inspired in part by public thinking-skill repos such as [cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills), [growth](https://github.com/zhu1090093659/growth), and [thinking-partner](https://github.com/mattnowdev/thinking-partner), along with standard decision-making concepts (Gary Klein's pre-mortem, reversibility and opportunity cost, first principles, and the XY problem).

## License

MIT.
