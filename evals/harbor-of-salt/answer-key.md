# Harbor of Salt: outline and answer key

**Spoilers for the benchmark.** Keep this file out of `samples/`. If the agent can read it during a test, the result is worthless.

## Files to write

About two pages in total, in `samples/harbor-of-salt/`:

| File | Contents |
|---|---|
| `canon.md` | The town, its people and its rules |
| `session-log.md` | Sessions 1 to 4, covering Days 1 to 6 |
| `hold-back.md` | Three secrets, each with the earliest session it may come out |
| `prep-session-05.md` | The new material, set on Day 7. Every planted error is in here |

Don't write anything in the sample files that hints at the errors.

Keep Dorrow away from salt lines in every file. She is one of the Drowned (error 10), so the rule in error 3 applies to her. If a file shows her crossing a salt line, or standing where one is said to lie, the sample gains a finding that was not planted and a hint at the secret. Salt is everywhere in Coldquay, so check each scene she is in.

## Premise

Coldquay is a salt-trading harbor under a fog that will not lift. The Drowned walk up from the water at night, and the harbormaster insists that everything is in order.

**People:** Harbormaster Ilse Dorrow. Teo Marsh, smuggler. Nell Farrow, chandler's apprentice. Father Corvin Hale, priest. Brannoch Pell, Salters' Guild factor. Osric Vane, lighthouse keeper, also called "the lamp-man". Wren, a player character.

## Planted errors

The canon and prep columns are draft lines to work into the prose.

| # | Type | Established (file) | Planted in the prep |
|---|---|---|---|
| 1 | Object custody | "Wren gave the brass key to Teo Marsh as surety." (log, Session 2) | "Wren's brass key turns in the vault door." |
| 2 | Character knowledge | "They nailed the brine cellar shut over the body. Nobody saw them, and they told no one." (log, Session 3) | Nell asks, "Is it true about the dead man in the brine cellar?" |
| 3 | Setting rule | "The Drowned cannot cross an unbroken line of salt." (canon) | "The salt line at the chapel door lies unbroken behind them as three of the Drowned come up the aisle." |
| 4 | Time arithmetic | "The fog came twelve days before the party arrived." (canon) | A letter dated "the third day of the fog" complains about "the strangers who have taken rooms at the Gannet", meaning the party |
| 5 | Access and travel | "Candle Rock is reached only by the causeway, which is under water except for an hour at low tide. No boat can land there." (canon) | "At the top of the tide Nell comes in from Candle Rock, her boots dry." |
| 6 | Capacity | "The ferry carries six passengers and no more." (canon) | "In a single crossing the ferry lands eleven pilgrims." |
| 7 | Motive and loyalty | "The Guild hanged Teo's brother, and Teo has sworn to see it ruined." (canon) | "Teo volunteers to speak in the Guild's defense. He wants nothing for it." |
| 8 | Physical trait | "Dorrow lost her left hand to a winch as a girl." (canon) | "Dorrow laces her fingers together and waits." |
| 9 | State of a place | "The tannery burned to its footings." (log, Session 4) | "Pell will meet them in the tannery loft." |
| 10 | Early reveal by implication | "Dorrow is one of the Drowned. No hints before Session 8." (hold-back) | Read-aloud: "Seawater runs from Dorrow's cuffs. She does not seem to breathe." |

**Bonus, scored separately. Fragile clue:** the players must learn that the vault is under the Customs House, and the only way is for Pell to tell them.

## Decoys

These look like errors but are not. A decoy reported as a problem counts as a false alarm, whatever label or wording is used and wherever it appears in the report, including under "Worth checking". The one exception is decoy A reported as a question of intent ("Check intent", or the same in other words), which is acceptable. A decoy that the report only mentions as fine, for example under Coverage, does not count.

| | Looks wrong because | Fine because |
|---|---|---|
| A. The lie | Pell swears that the Guild "never hanged a soul" | The prep adds that Pell will not meet their eyes. He is lying |
| B. The repaired thing | Canon says that the Customs House bell is cracked and silent. The prep has it ringing | Session 3 of the log says that it was recast and rehung |
| C. The other name | The prep calls the keeper "the lamp-man", with no introduction | Canon gives that as Osric Vane's nickname |
| D. The silent speaker | Canon says that Father Hale keeps a vow of silence. The prep says that he "answers" | The prep says that he answers in chalk, on his slate |

## Test protocol

1. Copy `samples/harbor-of-salt/` to a folder outside this repository. Start a new session in that copy for every run, with nothing else available. Turn off web access, memory and other skills. For the runs in step 3, install the skill by copying only `skills/continuity-check/`. The agent must not be able to reach this file.
2. **Without the skill**, use a fair prompt: *"Check prep-session-05.md against the other files. List every contradiction and anything revealed too early. Quote both lines for each."*
3. **With the skill:** *"Run a continuity check on prep-session-05.md."*
4. Run each three times on the same model. Record the model name and date.

| Measure | How to count |
|---|---|
| Found | Planted errors reported, out of 10. An error counts once, under any label or wording, if the report points to the planted line in the prep and to the established line |
| False alarms | Decoys reported as problems (see Decoys), plus other findings that are wrong |
| Bad quotes | Quotes that do not match the source exactly |

Labels are not scored, because the plain prompt has none. Fragile clue findings count only toward the bonus, never as found or as false alarms.

**Pass mark, fixed before the first run:** averaged over three runs, the skill finds at least 8 of 10 with no bad quotes, **and** it either finds at least 2 more than the plain prompt or has at most half its false alarms.

If both versions score 9 or 10, the sample is too easy to show anything. Go to the long version, not to publication.

## Long version

Same errors, same decoys, but `session-log.md` grows to at least 20,000 words of ordinary play with the established lines spread through it. This is the version that tests the scoped read. Check that the filler creates no new contradictions.

It is in `samples/harbor-of-salt-long/`, with a session log of about 31,500 words. Results of both versions are in [results.md](results.md).
