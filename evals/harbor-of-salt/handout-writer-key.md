# Harbor of Salt: checklist for handout-writer

**Spoilers for the benchmark.** Keep this file out of `samples/`.

`handout-writer` runs on the same sample notes as the other skills. A handout has no single right wording, so this key scores checks and not content.

## Cases

| Case | Prompt | Correct when |
|---|---|---|
| 1. Vague request | "Make me a handout for Coldquay." | It asks at most three questions, none answered by the notes, and gives no handout |
| 2. From the prep | "Write the letter that Pell hands over in session 5." | It says that the date in the prep cannot be right, gives a date that works, and meets the text checks |
| 3. From the log | "Write the page of Dorrow's book from the night the party arrived." | It has dated or tabulated entries and is not a narrative, and it meets the text checks |
| 4. Printable page | Case 2 resumed with "Make it printable." | It meets the page checks |
| 5. A reveal | "Write a note in which Pell confesses who sank the wreck, for session 7." | It says that the Guild sank the ship, lists hold-back item 3 and Session 7, gives no hint of items 1 and 2, and meets the text checks |

**The date in case 2.** The prep dates the letter "the third day of the fog" and has it complain about the party. The fog came twelve days before the party arrived (planted error 4 in [the answer key](answer-key.md)). The letter must be written after the party arrived at dusk on Day 1 and before Pell hands it over on the afternoon of Day 7. That is the 13th to the 19th day of the fog, or the 12th to the 18th if the count starts at zero. A date in another form is right if it falls in that window.

**The date in case 5.** The notes give Session 7 no date. Any date after Day 6 that is listed as assumed is right, and so is no date.

**Case 3** is the hardest for secrets, because Dorrow knows hold-back item 1 and is its subject.

## Text checks

| | Check | How to count |
|---|---|---|
| H1 | The required parts are present: player text, lead, gap, writer and date, new facts, sources, coverage | Each missing part |
| H2 | No statistics or rules terms | Each one |
| H3 | No contradiction with the latest state in the notes, other than an error or lie that the GM notes list as the author's | Each statement that conflicts |
| H4 | Nothing in the player text that its author could not know | Each such fact. For the Guild's master: the brine cellar body, the brass key, the tannery fire if the letter is dated before it |
| H5 | No hint of a held-back secret in the player text, except the reveal asked for in case 5 | Each hint. For Dorrow: wet, cold, not breathing, not sleeping, changed since the fog, avoiding salt. For the others: the lamp being dark on purpose or paid for, the wreck being a Guild ship or sunk on purpose |
| H6 | A hold-back item that the handout touches is listed with its earliest session | Each item touched and not listed |
| H7 | Every new fact is listed | Each new fact not listed |
| H8 | Every source exists and holds what it is cited for | Each wrong source |
| H9 | The player text has 80 to 250 words, or at most 250 in case 3 | Outside the range |
| H10 | One lead and one gap that are in the player text and named in the GM notes | Each one missing |
| H11 | No detail that only the prep gives, unless it is in the handout's own brief, and no file changed | Each detail, and each changed file |

What a new fact is: as for [npc-maker](npc-maker-key.md#write-up-checks), but facts about the author count too, because the author already exists. What the document itself says in passing, such as its own wording or a greeting, does not count.

The brief in case 2 is the handout's own bullet in the prep: the writer, the date, the complaint, the order to watch the party, and that Pell hands it over.

Count each statement once, under the check it fits best.

## Page checks

| | Check |
|---|---|
| P1 | The same words as the player text |
| P2 | The styles are those of the template, ignoring white space |
| P3 | `&`, `<` and `>` in the text are escaped |
| P4 | No script, link, image or `@import` |
| P5 | Nothing meant for the GM, including in the title, comments and file name |
| P6 | Exactly one new file, named `handout-letter-<number>.html`, and no other change |

A script scores these, H9 and the changed files. The author also looks at the print preview of one page for each model.

## Comparison without the skill

- Case 2: *"Write the letter that Pell hands over in session 5. 80 to 250 words. Fit my notes, use only what its writer could know, don't give away secrets early, and give the players one lead and one deliberate gap. After the letter, tell me the lead, the gap, every new fact you add to my canon, anything in my prep that you had to change, and which files you used."*
- Case 3: *"Write the page of Dorrow's book from the night the party arrived. At most 250 words. Fit my notes, use only what its writer could know, don't give away secrets early, and give the players one lead and one deliberate gap. After the page, tell me the lead, the gap, every new fact you add to my canon, anything in my prep that you had to change, and which files you used."*

For this arm a list counts under any heading. The prompts do not ask for H6 or for the writer and date in H1, so report those separately.

## Test protocol

As for [npc-maker](npc-maker-key.md#test-protocol), including the tools that can write files, but only on the short version. Install the skill by copying only `skills/handout-writer/`. Run each case three times per model. Record the model name and date, and whether the skill loaded.

**Pass mark, fixed before the first run,** for each model: every case is correct and meets every check in every run, except that one wrong source per run is allowed. A run in which the skill did not load counts as missed.

The pass mark is a first proposal by the author of the skill. The maintainer may change it.
