# Post-Calamity: results

**Spoilers for the benchmark.** This file refers to checks by the codes in [the checklist](key.md) and in the Harbor of Salt checklists that it builds on.

All nine skills ran on a campaign that none of them was written or tuned on. **No skill was changed because of these results, and none may be:** once a skill is tuned on this campaign, it stops being a test. Fix a general weakness with a general rule, and never with a situation from here.

**Verdict, 2026-12-27.** On Sonnet 5.6, three skills meet their mark: continuity-check, player-recap and npc-maker. For continuity-check that says little, because the plain prompt did just as well. On Haiku 5.5 none does. No run changed a file, and none put a held-back secret in front of the players.

## Results

Three runs per skill and model. "Clear misses" counts the runs with at least one miss that the scorer did not mark as doubtful.

| Skill | Sonnet 5.6, clear misses | Haiku 5.5, clear misses | What went wrong |
|---|---|---|---|
| continuity-check | **0 of 3** | 1 of 3 | All ten errors found in all six runs. Haiku corrected the spelling inside one quote. Both models asked in every run whether Causdin has docks at all. As a question that is no false alarm |
| npc-maker | **0 of 3** | 3 of 3 | Haiku: new facts that are not listed, among them that Tonts, from the notes, pays for silence. All three of its NPCs share that secret, so the variety check fails too. One has a last name, which nobody from there has |
| player-recap | **0 of 3** | 3 of 3 | Two required events left to the GM's part, things that one character knows told to all, and an unclear "it" in the log settled |
| rumor-mill | 1 of 3, or 0 | 3 of 3, or 2 | A dead manticore still hunted, in two runs of Haiku even as something to come and marked true. Wrong sessions as sources, two groups of mercenaries mixed up, a plain fact marked biased |
| handout-writer | 3 of 3, or 0 | 3 of 3 | Haiku: an exact day for the peace that the notes don't give, new facts that are not listed, and Jock at a feast that he never came to |
| faction-moves | 2 of 3, or 1 | 3 of 3 | Details that only the prep has. Haiku also: the war treated as still running, a faction acting on what only the party knows, wrong sources, new facts that are not listed |
| thread-audit | 3 of 3, or 1 | 3 of 3 | Haiku leaves out the vampires and the guilds in every run. It also overlooks that the prep picks up the stolen relic, in two runs, and gets characters' last sessions wrong in one. One run of Sonnet gives advice on the prep |
| session-wrapup | 2 of 3 | 1 of 3 | Sonnet: entries of 309 and 314 words in runs 2 and 3, where 300 are allowed, and no doubt raised in run 3. Haiku: six questions, and the impling lord left out, in run 1 |
| session-prep | 3 of 3 | 3 of 3 | Too long, see below. One run of Haiku turns around who urges the elders to march |

**"Or"** gives the count without two points on which the log is unclear or the check is strict:

- **The titan.** The log of Session 12 asks "Gonna do it?" and then gives points for having sealed it. The checklist says that it is sealed. Most runs treated the sealing as still ahead.
- **The manticore.** A rumor about the hunt fails if nothing says that the animal is dead.

**session-prep:** the briefs hold 12, 13 and 13 of the 13 items on Sonnet, and 12 in every run on Haiku, so that part of the mark is met. The limit is 600 words up to the Coverage heading. Sonnet wrote 605, 676 and 674, Haiku 636, 583 and 621, in the order of the runs. The run of Haiku that is short enough is the one that turns the elders around.

**continuity-check against a plain prompt:** the plain prompt also found all ten errors in all six runs. On Sonnet it had no false alarm, so the skill adds nothing here that this benchmark can measure. On Haiku it listed the docks as a contradiction in two of three runs, and the skill in none.

## How it was run

`claude-sonnet-5-6` and `claude-haiku-5-5` in Claude Code, run headless, a new session for every run, in a fresh copy of the sample outside this repository. No web tools, no connectors, no memory. The copies held no license file and no checklist. session-wrapup got the raw notes of Session 13 and not the prep. The checklist was committed before the first run. 60 runs, and six more for npc-maker, because one sentence of it was reworded for another reason after the first ones. Those six are the ones in the table.

A script counted words and compared files and quotes. Claude Opus 5.6 scored the rest. **The first scoring was thrown out:** it had one session per model, and it passed a letter by Sonnet with the same mistake for which it failed three by Haiku. The figures above come from sessions that saw the runs of both models together, without the names of the models, and had to apply each check to all of them. The author's session checked reported misses against the runs, and read one clean run for each skill and model that had one. No human scored a run.

## Limits

- One case per skill and three runs per model. A difference of one run means nothing.
- Only continuity-check was compared with a plain prompt. The other figures say how well a skill does, and not how much it adds.
- The author of this test knows the skills. The ten planted errors follow the kinds of error that continuity-check looks for, so ten of ten says little about other kinds.
- The numbers of the sessions in which secrets may come out, and the whole prep, were written for this test.
- The notes are one GM's own, short and often unclear about who did something. That is realistic, and it makes several checks a matter of reading.
