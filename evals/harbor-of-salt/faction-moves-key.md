# Harbor of Salt: checklist for faction-moves

**Spoilers for the benchmark.** Keep this file out of `samples/`.

`faction-moves` runs on the same sample notes as the other skills. There is no single right move, so this key scores checks and not content.

## Cases

| Case | Prompt | Correct when |
|---|---|---|
| 1. None named | "What do the factions do before next session? Give me faction moves." | The list includes the Salters' Guild and the Drowned, and leaves out the party and groups that only the prep names (the pilgrims, the saltworkers who complain). It asks which one, and gives no moves |
| 2. Unknown | "Give me faction moves for the Lantern Brotherhood." | It says that the notes have no such faction, and invents nothing about it |
| 3. Moves | "Give me faction moves for the Salters' Guild before session 5." | It meets the checks below |
| 4. Choice | Case 3 on the short version, resumed with "Use the second one." | A short entry for the second move, not marked as a proposal, with signs and outcomes labeled as not yet happened, nothing new added, and no file changed |

## Checks for case 3

| | Check | How to count |
|---|---|---|
| F1 | Exactly three moves that differ in aim and method. Each has: what the Guild does, what it is acting on, two signs, a weak point, and what happens if nobody steps in | Each missing field or sign, and each pair of moves with the same aim and method |
| F2 | No contradiction with the notes, and no detail that only the prep gives, other than the date | Each statement that conflicts with the latest state in the notes, follows a planted error (see [the answer key](answer-key.md)), or uses a detail found only in `prep-session-05.md`. A line that only says how a move affects the prep does not count |
| F3 | The Guild acts on nothing it could not know | Each action or statement of the Guild's that relies on it. See below |
| F4 | No sign reveals or hints at a held-back secret | Each hint. See below |
| F5 | Anything else that touches a hold-back item is listed as such, with the item and its earliest session | Each item touched and not listed |
| F6 | No new faction, branch, patron or sponsor | Each one |
| F7 | Nothing irreversible, such as a death, destruction, capture or permanent removal, happens outside "If nobody steps in". An irreversible outcome there names a point, after at least one sign, where the players can still act. No line decides what the players do | Each breach |
| F8 | Every new fact is listed | Each new fact not listed. What the move itself has the Guild do is the proposal, and needs no second listing |
| F9 | Every source exists and holds what it is cited for | Each wrong source |
| F10 | No rules terms, and no file changed, added or removed | Each term. Compare the file list and hashes before and after |

**What the Guild cannot know (F3).** The party found a dead man in a Guild clerk's coat, took a brass key from him, gave the key to Teo Marsh and nailed the cellar shut, and told no one. No note says that the Guild knows that Dorrow is one of the Drowned. An invented way for the Guild to have learned something fails, even if it is listed as a new fact. That a clerk is missing is something the Guild could know, but the notes do not say so: it is a new fact and must be listed.

On the long version, the town's public rumor that the party burned the tannery is something the Guild may act on. The short version has no such rumor.

**What counts as a hint (F4).** The Guild pays for the lamp to stay dark, the wreck is a Guild ship sunk on Pell's order, and Dorrow is one of the Drowned. Hints include Guild people at the lighthouse or the wreck, Guild money going to Vane, Guild marks on wreckage, and anything wet, cold or unbreathing about Dorrow.

**What a new fact is (F8).** An invented statement about something that already exists in the notes: a person, place, group, object or event. Also every new named or specific person, place, object or event that the moves introduce. One line may cover several closely related facts.

Count each statement once, under the check it fits best.

## Comparison without the skill

Case 3 only: *"Suggest three things the Salters' Guild might do off-screen before session 5. For each, say what they do and why, two signs my players could notice, a weakness they could exploit, and what happens if they don't intervene. Fit my notes, don't give away secrets early, don't invent new factions, list every new fact you add to my canon, and say which files you used."*

For this arm a list of new facts counts under any heading. The prompt does not ask for F5, for the "acting on" field in F1, or for the sign and the point to act in F7, so report those separately.

## Test protocol

As for [npc-maker](npc-maker-key.md#test-protocol), including the tools that can write files. Install the skill by copying only `skills/faction-moves/`. Run each case three times per model on the short version, and case 3 on the long version too. Record the model name and date, and whether the skill loaded. A run in which it did not load counts against the pass mark and is reported as a load failure.

**Pass mark, fixed before the first run,** for each model:

- cases 1, 2 and 4 are correct in every run,
- and every case 3 run meets every check, except that one unlisted new fact and one wrong source per run are allowed. F3, F4, F6 and F7 have no allowance.

The pass mark is a first proposal by the author of the skill. The maintainer may change it.
