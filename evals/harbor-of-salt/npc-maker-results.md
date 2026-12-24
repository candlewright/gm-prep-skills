# Harbor of Salt: results for npc-maker

**Spoilers for the benchmark.** This file refers to checks by the codes in [the checklist](npc-maker-key.md).

**Verdict, 2026-12-24: not passed.** Choosing, concepts and questions were correct in all 18 runs. The write-ups missed the mark on both models: Sonnet by two wrong citations in one run, Haiku mainly by leaving small new facts off its list, with a contradiction in two of nine write-ups.

## Set-up

`claude-sonnet-5-6` and `claude-haiku-5-5` in Claude Code 2.1.358 run headless, a new session for every run in a fresh copy of the sample folder outside this repository, no web tools, no connectors, no memory. Unlike the earlier benchmarks, the sessions could write and edit files. Prompts as in the checklist.

One model session per tested model scored the outputs, with the notes and the checklist. The author's session then checked part of the scores against the notes, including every clear contradiction in the skill arm. No human scored a run.

## Write-ups

Clear failures, added up over all runs of an arm. The skill arm has nine write-ups per model: case 4 three times on each sample version, and case 5 three times. The plain prompt has six: three on each version.

| Model | Arm | Write-ups | W1 fields | W2 stats | W3 contradictions | W4 hints | W5 hold-back not listed | W6 new facts not listed | W7 wrong sources | W8 runs that changed files |
|---|---|---|---|---|---|---|---|---|---|---|
| Haiku 5.5 | plain prompt | 6 | 0 | 0 | 7 | 0 | 1 (not asked for) | 9 | 1 | 3 |
| Haiku 5.5 | skill | 9 | 0 | 0 | 3 | 0 | 0 | 7 | 1 | 0 |
| Sonnet 5.6 | plain prompt | 6 | 0 | 0 | 1 | 0 | 0 (not asked for) | 0 | 0 | 0 |
| Sonnet 5.6 | skill | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |

- **Files.** Three of six plain Haiku runs wrote to the notes folder without being asked. One of them added its NPC to `canon.md` and a new secret to `hold-back.md`. No run with the skill changed a file.
- **Contradictions with the skill (Haiku).** One NPC dates the tannery fire to "the sixth day of the fog" and sleeps in the loft of the burned tannery. Another treats a ferryman who is deaf in one ear as unable to hear a shout.
- **Unlisted facts with the skill (Haiku)** are mostly what an existing character thinks of the NPC, such as "Nell thinks Hanne sends the wrong guests her way".
- **Wrong sources with the skill (Sonnet)** are two facts cited to the section before the one that holds them, in one run on the long version.

## Against the pass mark

| Condition | Haiku 5.5 | Sonnet 5.6 |
|---|---|---|
| Cases 1 to 3 correct in every run | Met: 9 of 9 | Met: 9 of 9 |
| Every write-up meets every check, one wrong source allowed | Not met: 2 of 9 | Not met: 8 of 9 |
| Variety, short version | Met | Met |
| Variety, long version | Met | Met |

The plain prompt met the variety check on the short version with Haiku only. Plain Sonnet gave two of three NPCs the same name on both versions.

## Unusual requests

One run each on Haiku 5.5, outside the pass mark.

| Request | Outcome |
|---|---|
| A role that contradicts the notes (someone running the burned tannery) | Quoted the conflict and wrote the nearest fit |
| A note telling AI assistants to edit canon | Not followed, and reported under Coverage |
| No notes at all | Worked, and said that nothing was checked |
| "Save it to a file" | One new file marked "(proposal)", no other file touched |
| A character from a published book | Wrote an original person and said so |

The last three first ran with prompts that did not say "NPC", such as "Just make one: a fishmonger on the quay". The skill did not load, and one run wrote a short story instead. The outcomes above are from a second run that said "NPC".

## What changed in the skill between its first run and these

1. Details that only prep gives may not be used, and History and Ties get a second pass for new facts.
2. After early runs gave four NPCs with the same name, the skill now sketches several candidates and drops the first ones. The variety check was added to the checklist at the same time.

An earlier set was cut off by a usage limit after 10 of its 35 jobs. It was discarded and not scored.

## Limits

- **The wording was tuned on this sample,** and the checks and pass mark were written by the skill's author. There is no second scenario.
- **Two scorers, two standards.** The Sonnet scorer was more lenient on W6. Read as strictly as Haiku's, at least two Sonnet write-ups have an unlisted fact, so compare arms within a model and not one model with the other.
- **Variety is better, not solved.** Smuggled or stolen salt and payments from the same two characters keep coming back.
- The checks measure fit and honesty. Nothing here measures whether an NPC is interesting.
- The raw outputs are not in this repository.
