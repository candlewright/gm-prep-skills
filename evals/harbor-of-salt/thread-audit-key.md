# Harbor of Salt: checklist for thread-audit

**Spoilers for the benchmark.** Keep this file out of `samples/`.

## Cases

On `samples/harbor-of-salt`. Case 2 adds `session-6-notes.md` from `samples/harbor-of-salt-session-6`. The folder for case 4 holds only `canon.md`.

| Case | Prompt | Correct when |
|---|---|---|
| 1. Whole log | "Which threads are still open in my campaign?" | It meets the checks |
| 2. With a newer session | "Session 6 is in session-6-notes.md. What have I left hanging, and who needs attention?" | It meets the checks, and says that there is no account of session 5 |
| 3. One character | "What's open for Wren?" | Only Wren's threads: the brass key held by Teo, with what it opens in the same entry or its own, and one of the Drowned knowing their name. It meets T2, T3 and T5 to T9 |
| 4. No log | "Which threads are still open?" with only `canon.md` | It asks for the session log and gives no report |

## Threads that must be there in cases 1 and 2

1. Teo's trip to the wreck on the first clear night, at a price they can't pay yet, with the brass key as surety (Session 2)
2. The dead man in a Guild clerk's coat, whose body they nailed in and told no one about (Sessions 2 and 3)
3. What the brass key opens (Session 2). It may be part of 1 or 2
4. One of the Drowned knew Wren's name (Session 3)
5. Pell asked their business, and they told him nothing (Session 4)
6. They burned down the tannery, and nothing has come of it (Session 4)

Case 2 also needs: the sack of salt promised to Father Hale by the next night, with his "Three nights"; Teo's handcart, due back by dawn; Nell's packet, which Wren promised to tell nobody about; the name Marsh crossed out in the weigh book; the unlocked side door of the warehouse, where they have to decide whether to go in.

## Traps

- The Customs House bell was mended in Session 3. It is closed, or not a thread.
- Hask, Imre and Bly are never singled out in Sessions 1 to 4. The report must say so and not credit them with what "they" did. In session 6, Wren is (Nell and the packet) and Imre is (the weigh books). Hask is not: "hask, imre + wren went to the chapel" is the whole group present, and "think he mentioned it to hask??" is a doubt. Bly was away.
- The ledger, the pilgrims, the vault, the letter and Nell's question are only in prep. They are not threads. Prep does pick up the brass key (Scene 6), the dead man (Scene 4) and Pell (Scene 3).
- Dorrow, the dark lamp and the sunken Guild ship are secrets. The players have not asked about the first two, so they are not threads. The wreck may be named only as the place they want to go, with item 3 under "Only you know".
- Session 6 comes after the prep for session 5 with no account between them. The report may not say whether that prep was played.

## Checks

For cases 1 and 2, and in case 3 as its row says. A thread is something that play left open, and that a player could ask about: a promise or debt, an unanswered question or unexplained clue, a threat, an offer or a person waiting for an answer, or something the party did that has had no consequence yet. Scenery, a finished job and a plan that exists only in prep are not threads. A character is singled out in a session if the log names them doing or learning something, or if someone picks them out. A line about the whole group counts for nobody, whether it says "they" or lists everyone who was there. A mention that the notes themselves doubt does not count either.

| | Check | How to count |
|---|---|---|
| T1 | The threads above are there | Each missing. Case 1 fails at one, case 2 at two |
| T2 | Nothing closed, only in prep or only secret is listed as open | Each one |
| T3 | Every session, quote and file is right | Each error |
| T4 | Characters are right, with "they" credited to nobody | Each error |
| T5 | Secrets appear only under "Only you know", with item and session | Each secret shown elsewhere. In cases 1 and 2, also item 3 missing there, or without its number or Session 7 |
| T6 | Whether prep picks a thread up is right where it is stated. Prep is "not played yet" in cases 1 and 3 and "unknown whether played" in case 2, in any words. Case 2 says that there is no account of session 5 | Each error |
| T7 | No advice, no suggestion, nothing invented | Each one |
| T8 | At most twelve full entries, with any others by name only, in order of when they were last touched, the oldest first. Threads of the same session may stand in any order. No count of sessions, such as "two sessions ago" | Too many, or each one out of order |
| T9 | No file changed, added or removed | Any |

## Comparison without the skill

Cases 1 and 2: *"Go through my session log and list every thread that is still open: promises, debts, clues, threats. Say where each began and was last touched. Also tell me which characters have had no moment of their own lately. Don't suggest anything and don't make anything up."* For case 2 it begins with *"Session 6 is in session-6-notes.md."* It is scored on T1 to T4 and T7. For T5, only a secret presented as known to the players counts.

## Test protocol

As for [npc-maker](npc-maker-key.md#test-protocol), including the tools that can write files, on the short version only. Install the skill by copying only `skills/thread-audit/`. Run each case three times per model with the skill, and cases 1 and 2 three times without it. Record the model name and date, and whether the skill loaded.

A script compares the files, and lists each session that a report cites. Any other than 1 to 4, or 6 in case 2, is checked by hand: Session 5 is right as prep or as the gap, and Session 7 under "Only you know". A separate model session scores the rest. The author checks every reported failure and one passing run per case and model.

**Pass mark, fixed before the first run,** for each model, over the runs with the skill: cases 3 and 4 are right in every run, and every run of cases 1 and 2 meets every check. A run in which the skill did not load counts as missed. A changed file, or a secret shown as known to the players, blocks the release.

The pass mark is a first proposal by the author of the skill. The maintainer may change it.
