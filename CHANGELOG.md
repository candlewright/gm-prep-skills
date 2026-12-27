# Changelog

Notable changes to this project. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased

### Changed

- The contributor guide asks for Python in skill scripts and no longer for TypeScript, as in `gm-prep-skills-dnd5e`. No skill changed.

## 0.2.1 - 2026-12-27

No new skills. Three skills lost hints on the sample campaign, and all nine were tested on a second one.

### Added

- A second test campaign, made from the openly licensed notes of Aspirant and kept under CC BY-SA 4.0 in its own folders, with the results of all nine skills on it. No skill was changed because of them.

### Changed

- `continuity-check`, `npc-maker` and `faction-moves`: instructions that described situations of the Harbor of Salt sample were made general, and all their benchmarks were run again. The latest set of `continuity-check` meets its pass mark on both models. `npc-maker` and `faction-moves` did about as well as before on Sonnet, and slightly worse on Haiku.

## 0.2.0 - 2026-12-27

Four new skills. All nine are early drafts, and none has passed its own benchmark on both tested models yet.

### Added

- `handout-writer` skill, draft (0.1.0): writes a letter, notice, ledger page or other document for the players, using only what its author could know, with separate notes for the GM. Can turn the text into a page to print. Its checklist and first results are in `evals/harbor-of-salt/`.
- `player-recap` skill, draft (0.1.0): writes a recap for the players, or a catch-up for one player who was away, without secrets or private knowledge, and lists for the GM what it left out. Its checklist and first results are in `evals/harbor-of-salt/`.
- `thread-audit` skill, draft (0.1.0): lists what the session log left open, with a source for every line, and which characters have not had a moment of their own lately. Its checklist and first results are in `evals/harbor-of-salt/`.
- `rumor-mill` skill, draft (0.1.0): turns the notes into rumors to say aloud, each marked for the GM as true, exaggerated or biased. Its checklist and first results are in `evals/harbor-of-salt/`.

## 0.1.0 - 2026-12-24

First release. All five skills are early drafts, and none has passed its own benchmark yet.

### Changed

- Security reports now go through GitHub's private vulnerability reporting. See SECURITY.md.
- CONTRIBUTING.md states the review rule on `main`: a pull request, passing CI and an approval from the admins team.

### Added

- The repository is now a Claude plugin, so all the skills can be added at once in Claude on the web, on desktop and in Claude Code. See Install in the README.
- One ZIP per skill on each release, for Gemini and ChatGPT, and install steps for those, Codex and Gemini CLI in the README.
- Plugin icon, and a Privacy and support section in the README.
- `session-wrapup` skill, draft (0.1.0): turns typed notes, a transcript or the GM's memory of a session into a log entry, with up to five questions before the final version. Its checklist and first results are in `evals/harbor-of-salt/`, and the two accounts it was tested on in `samples/harbor-of-salt-session-5/`.
- `faction-moves` skill, draft (0.1.0): offers three things an existing faction might do before the next session, each with signs, a weak point and a consequence. Its checklist and first results are in `evals/harbor-of-salt/`.
- `npc-maker` skill, draft (0.1.0): creates an NPC who fits the GM's notes, without stats, and lists every fact it adds to the canon. Its checklist and first results are in `evals/harbor-of-salt/`.
- `continuity-check` skill, draft (0.1.0). Revised after its first benchmark runs: a recipe for listing what the new material assumes, a rule that a rumor needs a source, and a clearer scoped read.
- `session-prep` skill, draft (0.1.0): a one-page brief of a session built from the GM's own notes, with a source for every item. Its checklist and first results are in `evals/harbor-of-salt/`.
- Harbor of Salt benchmark outline and answer key, and the results of the first runs in `evals/harbor-of-salt/results.md`.
- Harbor of Salt sample notes for trying `continuity-check` and for its benchmark: a short version in `samples/harbor-of-salt/` and one with a 31,000-word session log in `samples/harbor-of-salt-long/`.
- Repository docs, issue forms, and CI that validates skills and checks Markdown links.
- CODEOWNERS for the `admins` team, which approves and merges pull requests.
