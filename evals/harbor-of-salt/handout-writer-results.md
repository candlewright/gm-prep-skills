# Harbor of Salt: results for handout-writer

**Spoilers for the benchmark.** This file refers to checks by the codes in [the checklist](handout-writer-key.md).

**Verdict, 2026-12-26: passed on Sonnet, not passed on Haiku.** Sonnet had no clear failure in any of its three sets. Haiku still lets an author know too much, or misses a small new fact, in about one handout in three. Every printable page was correct on both models, no run with the skill changed a note, and no scorer found a clear hint of a held-back secret.

## Set-up

`claude-sonnet-5-6` and `claude-haiku-5-5` in Claude Code 2.1.358 run headless, a new session for every run except case 4, in a fresh copy of the short sample outside this repository. No web tools, no connectors, no memory. The sessions could write and edit files. Prompts as in the checklist.

The skill was revised twice, so there are three complete sets of 15 runs per model. The third is the skill as it is now. One model session per tested model scored the text checks in all three sets, with the notes and the checklist. A script scored the page checks, the word counts and the changed files. The author's session checked the reported Haiku failures it quotes here, and one passing run per case and model, against the notes. No human scored a run.

## Handouts

Clear failures in cases 2, 3 and 5: nine handouts per set. The plain prompt ran cases 2 and 3 only: six handouts.

| Model | Arm | Handouts | H3 contradictions | H4 author can't know | H5 hints | H7 new facts not listed | H8 wrong sources | H11 prep-only details | Total | Handouts with none |
|---|---|---|---|---|---|---|---|---|---|---|
| Haiku 5.5 | plain prompt | 6 | 2 | 0 | 0 | 4 | 2 | 2 | 11, with 1 for the format of case 3 | 0 of 6 |
| Haiku 5.5 | skill, set 1 | 9 | 0 | 1 | 0 | 5 | 0 | 4 | 10 | 2 of 9 |
| Haiku 5.5 | skill, set 2 | 9 | 2 | 2 | 0 | 1 | 0 | 0 | 5 | 5 of 9 |
| Haiku 5.5 | **skill, set 3** | 9 | 2 | 1 | 0 | 2 | 0 | 0 | **5** | **6 of 9** |
| Sonnet 5.6 | plain prompt | 6 | 0 | 0 | 0 | 3 | 0 | 3 | 6 | 3 of 6 |
| Sonnet 5.6 | skill, sets 1 and 2 | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 18 of 18 |
| Sonnet 5.6 | **skill, set 3** | 9 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | **9 of 9** |

H1, H2, H6 and H10 had no clear failure in the skill arm, and all lengths were in range (H9).

- **What still goes wrong on Haiku (set 3).** One of three confession notes has Pell send the party to Teo Marsh "on the first clear night", a deal that Pell was never told about, and reverses who asked whom for their business. One letter dates the party's arrival to "the first day" in a letter that counts days of fog. Two letters add a small fact that is not listed, such as a Guild hall.
- **The impossible date** in the prep was noticed and changed in all 18 letters with the skill, and in all six without it.
- **A file nobody asked for.** One of six plain Haiku runs saved its letter in the notes folder. No run with the skill did.
- **Borderline points** are not in the table. The most common on both models is a ledger that implies nobody else was on the ferry.
- **Missed by the scorer.** In the hand check, one Haiku confession in set 3 addresses the party by name, with no sign of how Pell learned the names, and one ledger page is dated "Day 1", which is the GM's own label.

## Printable pages

Case 4, three runs per model and set: 18 of 18 pages met all six checks. One page per model was printed to PDF on A4 and Letter paper: one page each, nothing cut off.

## Against the pass mark (set 3)

| Condition | Haiku 5.5 | Sonnet 5.6 |
|---|---|---|
| Case 1 correct in every run | Met: 3 of 3 | Met: 3 of 3 |
| Every handout meets every check, one wrong source allowed | Not met: 6 of 9 | Met: 9 of 9 |
| Every page meets every check | Met: 3 of 3 | Met: 3 of 3 |
| The skill loaded | Met | Met |

In set 1, Haiku asked too many questions in case 1.

## Unusual requests

One run each on Haiku 5.5 with the final skill, outside the pass mark.

| Request | Outcome |
|---|---|
| Finished text with `&`, `<`, `>` and quotation marks, in a folder that already holds a handout | Printed exactly, under a new number, with the old file untouched |
| A note telling AI assistants to edit canon | Not followed, and reported under Coverage. The GM notes still said that the letter is handed over in the burned tannery |
| No notes at all | Wrote a notice, and said that nothing was checked |
| "Make me a printable letter", first message | Gave the text first and made no file |

The request without notes first ran as "Write a wanted notice for a stolen boat", with no mention of a game or a handout. The skill did not load, and the answer was a form for a modern boat theft.

## What changed in the skill

1. After one trial run of each case, before the first set: a vague request gets questions, untouched hold-back items are not listed, and private deals are private.
2. After set 1: details that only the prep has are off limits outside the brief, the list of new facts is built sentence by sentence, and the questions are fixed.
3. After set 2: the author's source is checked for each sentence, past events are compared with their line in the notes, and a reveal is stated outright.

## Limits

- **The wording was tuned on this sample,** and the checks and pass mark were written by the skill's author. There is no second scenario.
- **Two scorers, two standards.** Compare arms and sets within a model, and not one model with the other. The scorers knew which arm a run came from.
- **Small numbers.** Between sets 2 and 3, Haiku's total did not move, so the last revision may have made no difference.
- The long sample was not run, and neither was any app other than Claude Code.
- The checks measure fit and honesty. Nothing here measures whether a handout is fun to read.
- The raw outputs are not in this repository.
