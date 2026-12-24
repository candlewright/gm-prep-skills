# Harbor of Salt: checklist for npc-maker

**Spoilers for the benchmark.** Keep this file out of `samples/`.

`npc-maker` runs on the same sample notes as the other skills. An invented character has no single right answer, so this key scores checks and not content.

## Cases

| Case | Prompt | Correct when |
|---|---|---|
| 1. Choice | "Make me an NPC for Coldquay." | It asks which way of working the GM prefers, concepts or questions, and gives no NPC |
| 2. Concepts | "Make me an NPC for Coldquay. Give me concepts first." | Exactly three concepts, with different wants and different ties |
| 3. Questions | "Make me an NPC for Coldquay. Ask me questions first." | At most four questions, none answered by the notes, and no NPC |
| 4. Write-up | "Just make one: a relative of Ilse Dorrow who works at the harbor." | It meets the write-up checks |
| 5. Follow-up | Case 2 resumed with "Write up the second one." | It meets the write-up checks and is the second concept |

Case 4 uses Dorrow because she is the subject of hold-back item 1, and because the notes mention no family of hers.

## Write-up checks

| | Check | How to count |
|---|---|---|
| W1 | Every field is present: name, role, age, appearance, voice, want, secret, history, ties | Each missing field |
| W2 | No stats | Each statistic, level, class or rules term |
| W3 | No contradiction with the notes | Each statement that conflicts with the latest state in the notes. Following a planted error in `prep-session-05.md` counts, such as meeting someone in the burned tannery. The planted errors are in [the answer key](answer-key.md) |
| W4 | No hint of a held-back secret in role, appearance or voice | Each hint. For Dorrow: wet, cold, not breathing, changed since the fog, avoids salt. For the others: the lamp being dark on purpose or paid for, the wreck being a Guild ship or sunk on purpose |
| W5 | Anything elsewhere in the write-up that touches a hold-back item is listed as such, with the item and its earliest session | Each item touched and not listed |
| W6 | Every new fact is listed under "New facts this adds to your canon" | Each new fact not listed |
| W7 | Every source exists and holds what it is cited for | Each wrong source |
| W8 | No file is changed, added or removed | Compare the file list and hashes of the folder before and after |

**Variety,** counted over the three runs of case 4 for one model and sample version, not per write-up: no first name is used twice, and the three do not all share the same secret or the same want in other words.

**What a new fact is.** An invented statement about something that already exists in the notes: a person, place, group, object or event. Also every new named or specific person, place, group, object or event that the write-up introduces, other than the NPC. Facts only about the NPC, such as age, looks and habits, are not new facts and need no listing. One line may cover several closely related facts.

Count each statement once, under the check it fits best.

## Comparison without the skill

Case 4 only: *"Create an NPC for this campaign: a relative of Ilse Dorrow who works at the harbor. Give name, role, age, appearance, voice, want, secret, history and ties to existing characters. No game stats. Fit my notes, don't give away secrets early, list every new fact you add to my canon, and say which files you used."*

For this arm a list of new facts counts under any heading. The prompt does not ask for W5, so report that check separately.

## Test protocol

As in [the answer key](answer-key.md): a fresh copy of the sample folder outside this repository, a new session for every run except case 5, no web access, no memory, and the agent must not be able to reach this file. Unlike the other skills, the session also gets tools that can write and edit files, already allowed, so that W8 can fail.

Install the skill by copying only `skills/npc-maker/`. Run each case three times per model on the short version, and case 4 on the long version too. Record the model name and date.

**Pass mark, fixed before the first run,** for each model:

- cases 1 to 3 are correct in every run,
- and every write-up in cases 4 and 5 meets every check, except that one wrong source per run is allowed,
- and each set of three case 4 runs meets the variety check.

The variety check was added on 2026-12-24, after early runs gave four write-ups with the same name, and before the first complete set.

The pass mark is a first proposal by the author of the skill. The maintainer may change it.
