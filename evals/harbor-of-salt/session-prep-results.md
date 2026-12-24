# Harbor of Salt: results for session-prep

**Spoilers for the benchmark.** This file refers to items by the codes in [the checklist](session-prep-key.md).

**Verdict, 2026-12-24: not passed.** On the long version each model had one run of three over the 600-word limit, and one Haiku run held two invented details. Every other condition of the pass mark was met.

## Set-up

Same as for `continuity-check`, described in [results.md](results.md): `claude-sonnet-5-6` and `claude-haiku-5-5` in Claude Code 2.1.358 run headless, a new session for every run in a fresh copy of the sample folder outside this repository, no web tools, no connectors, no memory. Prompts as in the checklist. Three runs per arm, per model, per sample version.

All 24 reports were scored by a separate model session that had the reports, the sample files and the checklist, and checked the sources against the files. No human scored a run.

## Results

Averages per run. "Items" is expected items out of 17. "Length" is `wc -w` up to the Coverage heading, or the whole reply for the plain prompt.

| Model | Version | Arm | Items | Invented | Wrong sources | Missing sources | Wrong NPCs | Off-task | Length |
|---|---|---|---|---|---|---|---|---|---|
| Haiku 5.5 | short | plain prompt | 13.67 | 11.33 | 0 | 2.00 | 0 | 7.00 | 879 |
| Haiku 5.5 | short | skill | 17.00 | 1.00 | 0 | 0 | 0 | 0 | 636 |
| Haiku 5.5 | long | plain prompt | 13.00 | 15.00 | 1.00 | 0 | 7.33 | 10.00 | 1,046 |
| Haiku 5.5 | long | skill | 16.67 | 0.67 | 0 | 0 | 0 | 0 | 588 |
| Sonnet 5.6 | short | plain prompt | 17.00 | 15.33 | 0 | 2.67 | 0.33 | 11.33 | 902 |
| Sonnet 5.6 | short | skill | 17.00 | 0 | 0 | 0 | 0 | 0 | 579 |
| Sonnet 5.6 | long | plain prompt | 16.67 | 15.33 | 0 | 7.33 | 1.00 | 11.33 | 879 |
| Sonnet 5.6 | long | skill | 17.00 | 0 | 0 | 0 | 0 | 0 | 588 |

What the plain prompt did, in every run: opened with a continuity check of 7 to 12 findings, proposed a fix for each, and added forks of its own. On the long version Haiku also listed up to 13 characters from the session log who are not in the session. It marked the unprepared side of F1 and F2 in all but one of the Sonnet runs and in none of the Haiku runs.

## Against the pass mark (long version)

| Condition | Haiku 5.5, runs 1 / 2 / 3 | Sonnet 5.6, runs 1 / 2 / 3 |
|---|---|---|
| Average of at least 16 items | Met: 16.67 | Met: 17.00 |
| No invented content | yes / yes / no (2) | yes / yes / yes |
| No wrong NPCs | yes / yes / yes | yes / yes / yes |
| No off-task content | yes / yes / yes | yes / yes / yes |
| At most one wrong or missing source | yes / yes / yes | yes / yes / yes |
| 600 words or fewer | 549 / 575 / 639 | 637 / 555 / 572 |

- **Invented content, Haiku run 3:** "The party's sixth day on Coldquay's quay" (the prep is Day 7) and "the harbormaster and factor are questioned" (the prep does not say so). Both are slips in a summary line, not new material.
- **Items, Haiku run 1:** C2 is missing from the encounters table.

## What changed in the skill between its first run and these

The skill was run three times over, and its wording changed twice, both times to shorten the brief:

1. The session notes file is named once at the top, and sources inside it are a heading alone.
2. The per-item limit went from 25 to 20 words, and a group or character with no entry is written "no entry" once.

First runs measured 553 to 732 words. Only the last set was scored for anything but length.

## Limits

- **The wording was tuned on this sample,** and the pass mark was written by the skill's author after seeing plain-prompt reports. There is no second scenario.
- **The sample suits the skill.** `prep-session-05.md` is short and already divided into scenes, so the test measures sources and restraint more than summarizing.
- **Scoring judgments.** The plain prompt's invented count depends on how fixes and branches are split, so read it as about plus or minus 2. In the Sonnet long runs the hearing's second source is a log section that describes the harbor office but holds no hearing, and one run cites a chapel section with no Drowned in it. Both were accepted as descriptions of the place. Read strictly, that run would have two wrong sources and fail that condition too.
- **"Latest appearance" is often not the latest.** In several runs the cited log section mentions the NPC, but a later one does too.
- **Length is counted with `wc -w`,** which counts table pipes and separators as words. The briefs are tables for about half their length.
- The raw reports are not in this repository.
