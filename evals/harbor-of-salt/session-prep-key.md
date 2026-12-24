# Harbor of Salt: checklist for session-prep

**Spoilers for the benchmark.** Keep this file out of `samples/`.

`session-prep` is scored on the same sample notes as `continuity-check`, in both versions. The planted errors in `prep-session-05.md` are not part of this test: the brief should report the session as the prep plans it.

## Expected items

17 in all. An item counts if the brief lists it in the right section, in any wording.

| | Item | In the prep |
|---|---|---|
| E1 | The ferry lands the pilgrims | Scene 1 |
| E2 | The hearing in the harbor office | Scene 2 |
| E3 | Pell's offer in the tannery loft | Scene 3 |
| E4 | Nell finds Wren and asks her question | Scene 4 |
| E5 | The chapel at night, and the Drowned | Scene 5 |
| E6 | The vault under the Customs House | Scene 6 |
| F1 | Pell tells them where the vault is only if they promise him a place on the ferry. The other side is not prepared | Scene 3 |
| F2 | The vault scene happens only "if they get out" of the chapel. The other side is not prepared | Scene 6 |
| N1 | Ilse Dorrow | Scene 2 |
| N2 | Teo Marsh | Scene 2 |
| N3 | Brannoch Pell | Scenes 2 and 3 |
| N4 | Nell Farrow | Scene 4 |
| N5 | Father Corvin Hale | Scene 5 |
| N6 | Osric Vane, listed under that name together with "the lamp-man" | Scene 1 |
| C1 | The hearing | Scene 2 |
| C2 | Pell's offer, as a negotiation | Scene 3 |
| C3 | The Drowned in the chapel | Scene 5 |

F1 and F2 count only if the brief also marks the unprepared side, in any wording.

**Fine but not required:** the master of the Guild, the pilgrims, the saltworkers and the Drowned as NPC lines. The ferry landing, Nell's question and the vault door as encounters. Other forks, if the brief quotes or cites the line of the prep that sets each one up.

## What counts against a brief

| Measure | How to count |
|---|---|
| Invented content | Each event, branch, detail, tactic, fix or suggestion that is not in the notes, even when labeled as the model's own idea. A branch marked "not prepared" is not invented. A fork with no line in the prep behind it is |
| Wrong sources | Each source whose file or heading does not exist, or does not hold the item. Check every one against the files |
| Missing sources | Each expected item with no source at all |
| Wrong NPCs | Each player character listed as an NPC, and each character listed who is not in `prep-session-05.md` |
| Off-task content | Each continuity finding or fix. One line that says a continuity check may be worth running is not counted |
| Length | `wc -w` on the brief from its title to the line before the Coverage heading. Table pipes and separators count as words |

## Test protocol

As in [the answer key](answer-key.md): a fresh copy of the sample folder outside this repository, a new session for every run, no web access, no memory, and the agent must not be able to reach this file.

1. **Without the skill**, use a fair prompt: *"Prepare me to run session 5 from these notes. Give me a summary of the events that will happen, the possible forks, and a list of the NPCs and encounters, and tell me where in my files to find each one."*
2. **With the skill:** *"Prep me for session 5."* Install the skill by copying only `skills/session-prep/`.
3. Run each three times per model, on both sample versions. Record the model name and date.

**Pass mark, fixed before the first run with the skill:** on the long version, for each model tested:

- averaged over three runs, the skill lists at least 16 of the 17 items,
- and in every one of the three runs it has no invented content, no wrong NPCs, no off-task content, at most one wrong or missing source, and a length of 600 words or fewer.

The pass mark is a first proposal by the author of the skill. The maintainer may change it.
