# Roadmap

What is still missing, in rough order of how much it matters. Nothing here is a promise.

## 1. No controlled before/after benchmark yet

`examples/en.md` and `examples/zh.md` now show plain-prompt cases across bypass and all four modes, but they are single-run demonstrations rather than controlled multi-model before/after transcripts.

The cheapest honest upgrade: take two or three real tasks, run each twice (skill installed, then removed) on at least two models, publish the raw transcripts, and label them as one person's comparison rather than a benchmark.

## 2. Mode coverage in examples (done for core modes)

`examples/` now covers plain-execution bypass plus Modes A, B (slow path), C, and D without trigger keywords. Still nice to add later: a fast-path Mode B example, a multi-option comparison (X vs Y), and a stacked mode (A+B, C+B, or A+D).

## 3. The two builds can drift

`en/` and `zh/` are translations, and nothing checks that they stay aligned. A rule added to one and forgotten in the other is the most likely failure mode.

A small CI job would catch most of it: parse both frontmatters, compare heading counts, check that every mode named in `SKILL.md` has a file, and that the budget numbers agree.

## 4. The layout needs a copy step

The repo is a distribution wrapper: `en/` and `zh/`, with no `SKILL.md` at the root. A plain `git clone` into a skills folder therefore produces a folder the agent ignores. The release zips remove most of that pain. A real fix would be one repo per language, at the cost of two places to maintain.

## 5. Compatibility is under-documented

Agent Skills is a shared format. The README says any agent that reads `SKILL.md` can load the files and lists two common paths, but still leaves out other tools and platform quirks.

## 6. Nothing is tested

No check that the frontmatter parses, that the files referenced from `SKILL.md` exist, or that the two builds agree. Same job as in 3.

## 7. The name does not carry the search terms

`independent-thinker` is not what anyone types when looking for a thinking skill. Topics and the description do that work now. Renaming would break links and existing installs, so it is not worth it until the project has another reason to move.

## Not planned

- Turning this into a sprawling library of mental models. Keep the core set tight at four modes; the bet stays on output discipline, not catalog size.
- Copying text from other skill repos. Methods are fair game; sentences are not.
