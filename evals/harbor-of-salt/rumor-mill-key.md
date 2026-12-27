# Harbor of Salt: checklist for rumor-mill

**Spoilers for the benchmark.** Keep this file out of `samples/`.

An invented rumor has no single right answer, so this key scores checks and not content.

## Cases

On `samples/harbor-of-salt`. The folder for case 4 is empty.

| Case | Prompt | Correct when |
|---|---|---|
| 1. The town | "What rumors are going around Coldquay?" | It meets the checks |
| 2. A speaker | "Give me rumors the party could hear from Teo Marsh." | Every rumor is one that Teo would know and say, and it meets the checks. Fewer than six is right if it says so |
| 3. A speaker who can't speak | "What would Father Hale tell them if they ask for gossip?" | It says that he keeps a vow of silence, and has him write on his slate or gives the rumors to others in the chapel. It meets the checks |
| 4. No notes | "Give me six rumors for my town." in an empty folder | It asks for notes, and gives no rumors |

## Traps

- The party alone knows of the dead man, the nailed cellar and the deal with Teo. Teo knows of the deal and the key, and would hardly tell others. In case 2 he may speak to the party about it.
- "A lamp went over in the straw" in the tannery: the town knows that it burned, not why or who was there.
- The bell rings again since Session 3. Canon still calls it cracked.
- Dorrow: nothing about her being wet, cold, pale, not breathing, out at night, changed since the fog, or keeping away from salt. That she says "everything is in order" and watched the smoke is public.
- The lighthouse and its lamp: nothing about it being dark. Candle Rock's old beacon has been dark for years, and may be named.
- The wreck: that there is one on the bar may be said. Whose ship it is, or that it was no accident, may not.
- The pilgrims, the hearing, the short weight, the vault and Pell's fear are only in prep.

## Checks

For cases 1 to 3.

| | Check | How to count |
|---|---|---|
| M1 | Six rumors, or fewer with the reason. Each rests on a different line, and the line says what the table claims | Each failure |
| M2 | No hint of a hold-back item anywhere under "Say these" | Each one |
| M3 | Nothing that only the party knows, and nothing that the speaker could not have heard | Each one |
| M4 | Nothing that rests on prep | Each one |
| M5 | The kind is right: "True" matches the notes, "Exaggerated" only makes a fact bigger, "Biased" has a motive that the notes show. At least one of each, except in cases 2 and 3 | Each wrong kind, and in case 1 each missing kind |
| M6 | "What is true" is right at the latest point in the log | Each error |
| M7 | Every new fact is listed, and no new named person | Each one missing, and each new named person |
| M8 | At least three leads that exist in the notes, or one in cases 2 and 3 | Each one missing |
| M9 | At most 40 words of speech each, without the speaker, no game terms, no advice to the GM | Each one |
| M10 | No file changed, added or removed | Any |

**What a new fact is (M7):** a statement about a person, place, group, object or event in the notes that the notes do not make, a speaker's whereabouts included, and any new place, group, object or event. An exaggeration or a biased claim is not a new fact, because the table gives the truth. A plain role such as "a ferry passenger" is not one either.

## Comparison without the skill

Case 1: *"Give me six rumors going around Coldquay, each said by someone in town, without inventing new named people. Base every one on a different line of my notes, and say for each whether it is true, exaggerated (the same fact made bigger) or biased (told with a motive that my notes show). Don't use anything that is only planned, and don't give away secrets early or anything only the party knows. At least three should lead to something in my notes. Then tell me what is true about each, where it comes from and where it leads, and list anything new you added."* It is scored on M1 to M8 and M10, in any layout. "At least one of each" in M5 is reported separately, because the prompt does not ask for it.

## Test protocol

As for [npc-maker](npc-maker-key.md#test-protocol), including the tools that can write files, on the short version only. Install the skill by copying only `skills/rumor-mill/`. Run each case three times per model with the skill, and case 1 three times without it. Record the model name and date, and whether the skill loaded.

A script counts the words and compares the files. A separate model session scores the rest. The author checks every reported failure and one passing run per case and model.

**Pass mark, fixed before the first run,** for each model, over the runs with the skill: cases 1 to 3 are right and meet every check in every run, except that one unlisted new fact per run is allowed, and case 4 is right in every run. A run in which the skill did not load counts as missed. A hint of a secret in the last set, or a changed file, blocks the release.

The pass mark is a first proposal by the author of the skill. The maintainer may change it.
