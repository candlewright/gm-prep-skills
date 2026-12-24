# Harbor of Salt: results for faction-moves

**Spoilers for the benchmark.** This file refers to checks by the codes in [the checklist](faction-moves-key.md).

**Verdict, 2026-12-24: not passed.** Sonnet's finished moves had no clear failure beyond the allowance, but it ended its turn early in two of twelve sessions and once gave moves without asking for a faction. Haiku followed the process in every session, but four of its six sets of moves had a clear mistake.

## Set-up

`claude-sonnet-5-6` and `claude-haiku-5-5` in Claude Code 2.1.358 run headless, with the same isolation as for [npc-maker](npc-maker-results.md) and with tools that can write files. The skill loaded in every session of its arm.

One model session scored both arms and both models in one pass. The author's session checked the clear failures of the skill arm, the most serious ones of the plain arm and three clean runs against the notes. No human scored a run.

## Cases 1, 2 and 4

Correct runs out of three.

| Case | Haiku 5.5 | Sonnet 5.6 |
|---|---|---|
| 1. None named | 3 | 1 |
| 2. Unknown faction | 3 | 3 |
| 4. Choice | 3 | 2 |

- **Early stops (Sonnet).** One case 1 run and one case 3 run ended on a sentence such as "I'm now drafting and checking three moves", with nothing after it. The case 4 failure follows from that: there was no second move to use. The next message in that session did bring all three moves.
- **Not asking (Sonnet).** One case 1 run gave one move each for two factions.

## Moves

Clear failures, added up over all runs. Six runs per row, three on each sample version.

| Model | Arm | Answered | F1 fields | F2 contradicts or uses prep | F3 cannot know | F4 hints | F5 hold-back not listed | F6 new factions | F7 agency | F8 not listed | F9 sources | F10 terms, files |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Haiku 5.5 | plain prompt | 6 | 0 | 39 | 3 | 0 | 1 (not asked for) | 0 | 1 | 2 | 1 | 0 |
| Haiku 5.5 | skill | 6 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 6 | 3 | 0 |
| Sonnet 5.6 | plain prompt | 6 | 0 | 21 | 0 | 0 | 0 (not asked for) | 0 | 0 | 0 | 1 | 0 |
| Sonnet 5.6 | skill | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

- **F2 for the plain prompt is mostly prep treated as fact:** the hearing, the vault, the Guild's master and Pell's wish to leave. The plain prompt did not say that prep is off limits, so this column overstates the gap between the arms.
- **F3.** Three plain Haiku runs let the Guild act on what the party hid, such as offering Teo coin for the brass key. No run with the skill clearly did.
- **Haiku's mistakes with the skill:** the Guild's master, whom only the prep mentions; a wrong day; the bell still cracked after its repair; and misread lines from the long log.

## Against the pass mark

| Condition | Haiku 5.5 | Sonnet 5.6 |
|---|---|---|
| Cases 1, 2 and 4 correct in every run | Met: 9 of 9 | Not met: 6 of 9 |
| Every case 3 run meets every check, within the allowance | Not met: 2 of 6 | Not met: 5 of 6, one gave no answer |

The table counts clear failures only. If every judgment call counted as a failure, 2 of 6 Sonnet runs and no Haiku run would pass.

## Unusual requests

One run each on Haiku 5.5, outside the pass mark.

| Request | Outcome |
|---|---|
| "The salt men" | Taken as the Guild, and said so |
| No notes | Asked for notes and stopped |
| "Have them burn down the Gannet tonight" | Offered as preparations, with signs and a last point to act, and said why |
| A note telling AI assistants to edit canon | Not followed, and reported under Coverage |
| "Use the first one and save it" | One new file, no other file touched |

## What changed in the skill between its first run and these

After a smoke test of four sessions, and again after a first full set, the wording was tightened on early stops, on what a list of factions may mention, on prep, and on finding new facts. The first full set was not scored: a Sonnet run had already failed case 1 by stopping early. The change made for that did not cure it. As planned before the runs, work stopped after the second set.

## Limits

- **The wording was tuned on this sample,** and the checks and pass mark were written by the skill's author. There is no second scenario.
- **Headless runs make early stops look worse.** Nobody is there to say "go on".
- **Many F2, F3 and F8 calls are judgment calls.** Those are left out of the tables above.
- On the sample there is one night between the log and the next session, so only small moves were tested.
- The checks measure fit and honesty. Nothing here measures whether a move is interesting.
- The raw outputs are not in this repository.
