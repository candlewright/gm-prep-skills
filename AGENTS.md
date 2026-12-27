# Guide for contributors and coding agents

Open AI skills for tabletop RPG game masters, following the [Agent Skills specification](https://agentskills.io/specification). One maintainer with limited time: keep every change small.

## What belongs here

- A skill belongs here only if it would still work with a different game system. Skills that need one system's rules go in a separate repository.
- Skills help a human GM prepare. They read notes. They never run the game.
- A skill may propose new material if it marks it as a proposal, lists what it adds to the canon, and never edits existing notes.

## Skill folders

- Each folder in `skills/` is self-contained. It must work when copied out on its own.
- `SKILL.md` stays under 500 lines.
- References are one level deep: `SKILL.md` links to files in the skill folder, and those files do not link on to others.
- The folder name equals `name` in the frontmatter.

## Scripts

- Never let the model do math that a script can do.
- A script in a skill is Python 3.9 or later, with only the standard library and no build step. Some apps refuse a skill that contains `.mjs` files.
- No skill here has a script yet. The first one that does brings its tests, in `tests/`, and a CI job that runs them.

## Content

- Never commit copyrighted rulebook or setting text. The one exception is openly licensed material for a benchmark, in a folder of its own with a `LICENSE.md` that gives the license, the credit and the changes. Never quote it in a skill or in any other file.
- Never commit private campaign notes. The git-ignored `private/` folder is for the maintainer's own.

## Benchmarks

- Benchmark answers live only in `evals/`, never in `samples/`.
- Run benchmarks from a copy of the sample folder outside this repository, so the agent can't read the answer key.

## Before you commit

- Run the two checks in [CONTRIBUTING.md](CONTRIBUTING.md#validate). CI runs the same ones.
- Add a line to [CHANGELOG.md](CHANGELOG.md) under Unreleased.
