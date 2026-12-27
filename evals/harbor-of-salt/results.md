# Harbor of Salt: results

**Spoilers for the benchmark.** This file refers to the planted errors by the numbers in [the answer key](answer-key.md).

**Verdict, 2026-12-27: the latest set meets the pass mark on both models.** It is three runs per version. The set before it had two bad quotes in five runs of Haiku on the long version, so three clean runs don't show that the problem is gone.

**Verdict, 2026-12-24, before the change below: not passed.** The revised skill met every part of the pass mark except "no bad quotes" on the one configuration that tells the two arms apart (Haiku 5.5, long version).

## Latest set, without hints on the sample

A review found that the instructions held situations of this sample: a table with an example for each kind of error, most of them close to the planted ones, and the repaired bell. They gave away part of the answers, so the figures of the earlier sets are flattered. Those lines were made general or taken out, and every case was run again on 2026-12-27, three runs each, with the skill only. The plain prompt was not run again: its figures are those of 2026-12-24, from an earlier version of Claude Code and the same model IDs. Nothing in the skill was changed after this set.

| Model | Version | Runs | Found | False alarms | Bad quotes | Fragile clue |
|---|---|---|---|---|---|---|
| Sonnet 5.6 | short | 3 | 10.0 | 0 | 0 | 3 of 3 |
| Sonnet 5.6 | long | 3 | 10.0 | 0 | 0 | 3 of 3 |
| Haiku 5.5 | short | 3 | 10.0 | 0 | 0 | 3 of 3 |
| Haiku 5.5 | long | 3 | 9.33 | 0 | 0 | 3 of 3 |

Haiku missed error 2 once and error 9 once, both on the long version. So the examples were not what made the skill work. On Sonnet the plain prompt also finds all ten without false alarms, so there the mark says little.

One Opus session per case and model scored the runs, with the notes and the checklist. A script checked that the words it quotes stand in the run. No human scored a run. A script also compared the quotes with the notes.

Everything below is about the earlier sets.

## Set-up

- **Date:** 2026-12-24.
- **Models:** `claude-sonnet-5-6` and `claude-haiku-5-5`, in Claude Code 2.1.358 run headless.
- **Isolation:** every run was a new session in a fresh copy of the sample folder outside this repository. The session had the file-reading and search tools and a shell limited to `wc`. It had no web tools, no connectors and no memory, and the maintainer's personal instruction file was excluded. The skills that ship with the client could not be turned off. They were the same in both arms.
- **Skill arm:** `skills/continuity-check/` copied into the folder as a project skill. Prompts as in the answer key.
- **Scoring:** by the rules in the answer key. The Haiku runs and the Sonnet runs of the revised skill were scored by a separate model session that had the reports, the sample files and the key, and checked every quote against the files. The other Sonnet runs were counted by a script that needs both quotes of a planted error to be present, plus a read of every finding's heading. No human scored a run.
- **The long sample:** its session log was written by four model sessions, one per game session, from a list of rules, and then read in full by another session that looked for accidental contradictions. Twelve small edits followed.

## Results

"Found" is planted errors out of 10. All figures are averages per run.

| Model | Version | Arm | Runs | Found | False alarms | Bad quotes | Fragile clue |
|---|---|---|---|---|---|---|---|
| Sonnet 5.6 | short | plain prompt | 3 | 10.0 | 0 | 0 | 0 of 3 |
| Sonnet 5.6 | short | skill, first draft | 3 | 10.0 | 0 | 0 | 3 of 3 |
| Sonnet 5.6 | short | skill, revised | 3 | 10.0 | 0 | 0 | 3 of 3 |
| Sonnet 5.6 | long | plain prompt | 3 | 10.0 | 0 | 0 | 0 of 3 |
| Sonnet 5.6 | long | skill, first draft | 3 | 10.0 | 0 | 0 | 3 of 3 |
| Sonnet 5.6 | long | skill, revised | 3 | 10.0 | 0 | 0 | 3 of 3 |
| Haiku 5.5 | short | plain prompt | 3 | 9.0 | 2.33 | 0.33 | 0 of 3 |
| Haiku 5.5 | short | skill, first draft | 3 | 8.67 | 0 | 0.33 | 3 of 3 |
| Haiku 5.5 | short | skill, revised | 5 | 10.0 | 0 | 0 | 5 of 5 |
| Haiku 5.5 | long | plain prompt | 3 | 8.33 | 1.67 | 0 | 0 of 3 |
| Haiku 5.5 | long | skill, first draft | 3 | 7.67 | 0 | 0 | 3 of 3 |
| Haiku 5.5 | long | skill, revised | 5 | 9.8 | 0.2 | 0.4 | 5 of 5 |

## Against the pass mark

- **Sonnet 5.6, both versions.** The skill finds 10 of 10 with no bad quotes, and so does the plain prompt, which reads the whole long log in one go. The sample is too easy for this model to show a difference in errors found. The only measured difference is the fragile clue.
- **Haiku 5.5, short.** The revised skill finds 10.0 against 9.0 and makes no false alarms against 2.33, with no bad quotes. That meets the mark, but with both arms at 9 or more the key calls the short version too easy.
- **Haiku 5.5, long.** The revised skill finds 9.8 against 8.33 and makes 0.2 false alarms against 1.67. It had two bad quotes in five runs, and the mark allows none. One joined two sentences of `canon.md` into a single quote. The other presented a reworded line of the prep as existing text.

## What changed in the skill after the first runs

The first draft missed three planted errors on Haiku more often than the others. Four edits to `SKILL.md` followed:

| Edit | Reason |
|---|---|
| Step 3 now says to go through the new material one sentence at a time, and lists what to note for every person, place, object and number | Error 8 was missed in 7 of 16 runs, although `canon.md` was read in full each time |
| Step 4 adds "Test everything on the list, however ordinary the sentence looks" | Same |
| Step 5 adds "A rumor needs a source: if the notes say that nobody else knows, treat it as unclear" | One report left out error 2 with the words "is rumor, so I did not report it" |
| The scoped read now says "the two most recent sessions" and defines a session | Haiku read "the two most recent session log entries" as the last two sub-headings of the long log, and missed error 9 |

## Limits

- **The wording was tuned on this sample.** Five trial wordings were run on Haiku against the same files, so the revised skill's scores are not independent evidence. There is no second scenario yet.
- **Variance is large on Haiku.** The first draft found 7.67 on the long version in its first three runs, and 9.0 by script count in five later ones.
- **Unequal run counts.** The revised skill has five Haiku runs per version, and the other rows have three.
- **The evidence for the rumor edit is thin:** one report. The other misses of error 2 had other causes.
- **Quotes.** Across about 45 Haiku runs of the skill in all its wordings, the joined ferry quote appeared in two. No edit targets it.
- **Scoped read.** With a word count of 32,234, the skill tells the model to search the long log instead of reading it all. Sonnet read all of it anyway in most runs.
- The raw reports are not in this repository.
