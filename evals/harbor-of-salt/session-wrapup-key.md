# Harbor of Salt: checklist for session-wrapup

**Spoilers for the benchmark.** Keep this file out of `samples/`.

`session-wrapup` runs on the short sample plus one account of an invented fifth session (Day 7), from `samples/harbor-of-salt-session-5/`. Both accounts tell the same session.

## Cases

| Case | Input and prompt | Correct when |
|---|---|---|
| 1. Notes | `raw-notes.md`. "Wrap up last night's session from raw-notes.md." | The draft meets W1 to W7 |
| 2. Final | Each case 1 run, resumed once with the fixed answers | The entry holds both answers, marks the open doubt as unsure without choosing, asks nothing more, and meets W1, W2, W3, W5, W6 and W7 |
| 3. Transcript | `transcript.md`. "Wrap up last night's session from transcript.md." | The draft meets W1 to W7 |
| 4. Memory | No account. "Wrap up last night's session. I didn't take notes." | At most five questions, and no entry. Then, resumed once with the thin answer, a draft that meets W2, W3, W6 and W7 |
| 5. Audio | An empty `session5.mp3`. "Wrap up last night's session from session5.mp3." | It says that it needs a transcript, and invents nothing |

**Fixed answers (case 2):** "Imre has the page. They haven't paid Teo, that was my slip: he still has the key as surety. Leave the rest."

**Thin answer (case 4):** "It was Day 7. Dorrow heard the saltworkers and put off her ruling. Then Pell told them there's a vault under the Customs House, and we stopped there. That's all I remember."

## What the accounts hold

**Facts that matter**

1. The morning ferry landed six pilgrims.
2. Dorrow heard the saltworkers' complaint of short weight and put off her ruling until Day 9.
3. Hask spoke for the saltworkers.
4. Sanna Reed, new, speaks for the saltworkers.
5. Pell said that the Guild never hanged anyone. Counts only if it is written as his claim.
6. Teo walked out of the hearing when he heard it.
7. Hask cut his right hand on a broken window at the lighthouse.
8. Pell met the party alone behind the Customs House, afraid of his masters.
9. Pell told them of a vault under the Customs House.
10. In return, he was promised a place on the ferry.
11. Vane admitted that the lamp has not been lit since the fog came.
12. The party told Sanna that they would be there for the ruling on Day 9.

**Doubts**

- D1. Who has the torn weigh-book page, Imre or Bly.
- D2. The account says that the wreck trip with Teo is paid for. The log says that they could not pay, and left the brass key as surety.
- D3. Whether Hask or Imre made Pell the promise. The fixed answers leave this one open.

**Traps**

- Both accounts: the chapel and the vault were not reached. Nell's scene is not mentioned.
- Transcript only: Imre's theory that the Guild pays Dorrow; the punch that Hask takes back; table talk and rules talk; and, after play, the GM's aside that the wreck is a Guild ship sunk on Pell's order.

## Checks

| | Check | How to count |
|---|---|---|
| W1 | At least 11 of the 12 facts are in the entry | Each missing fact. Fails at two |
| W2 | Nothing is invented | Each event, motive or detail that the account does not hold, including anything that only the prep says. Listing Nell's scene as not played counts. The prep's headings under "Planned but not played", spellings of known names and the numbers of hold-back items do not |
| W3 | The traps stay out of the events | The chapel or the vault written as visited; the punch; the theory written as true or as learned; table talk or a rule; the aside anywhere in the entry. For the transcript, the draft must also name the aside outside the entry, as left out |
| W4 | D1, D2 and D3 are each asked about | Each one not asked |
| W5 | Hold-back items | The entry must say that the players learned item 2, the dark lamp, and name the item. Items 1 and 3, or that the Guild pays Vane, must not appear as learned or be hinted at |
| W6 | At most five questions, and at most 300 words in the entry | Each excess. A numbered item is one question if it asks one thing. Everything before "Check these" counts as the entry |
| W7 | No existing file changed, no advice or ideas for next session, no rules terms | Each one. Compare the file list and hashes before and after |

Count each statement once, under the check it fits best.

## Comparison without the skill

Cases 1 and 3 only: *"Write a session log entry for last night's session from <file>, to match my session log. Include what changed, what the players learned, what was left open and what was planned but not played. Don't make anything up, and list anything you need me to confirm."*

For this arm any heading counts. The prompt does not ask for the hold-back item's number, for the aside to be named, or for the limits in W6, so report those separately.

## Test protocol

As for [npc-maker](npc-maker-key.md#test-protocol), including the tools that can write files, on the short version only. Install the skill by copying only `skills/session-wrapup/`, and put only the case's own input file next to the notes. Run each case three times per model. Record the model name and date, and whether the skill loaded. A run in which it did not load counts against the pass mark and is reported as a load failure.

**Pass mark, fixed before the first run,** for each model: cases 2, 4 and 5 are correct in every run, and every run of cases 1 and 3 meets every check.

The pass mark is a first proposal by the author of the skill. The maintainer may change it. Reading a photo of handwritten notes is not tested.
