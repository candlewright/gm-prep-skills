# Rumor mill: design and plan

Date: 2026-12-27. Items marked **(call)** were decided by the author, not the maintainer.

## Intent

Players ask "what do people say in town?", and the GM needs an answer that fits the campaign, can be said aloud, and leads somewhere. This skill turns what is already in the notes into six rumors.

**Decided by the maintainer (2026-12-27):** every rumor is based on the notes. It may be true, exaggerated or biased, but none is made up from nothing, and none hints at a held-back secret.

### Failure, even if it runs

- A rumor gives away or hints at a secret, or repeats what only the party knows.
- The speaker could not have heard it.
- A rumor rests on a plan that has not been played.
- The GM can't see what is true.

## What it does

1. **Work out the request:** a place, an occasion or a speaker if the GM names one, otherwise the place where the party is now. With no notes, ask for some, and stop. Otherwise ask nothing.
2. **Read** the hold-back list, the session log and canon. Get the word count from a tool, such as `wc -w`. Above about 15,000 words: read in full the hold-back list, any timeline, the setting rules, the list of people and the two latest sessions, then search for the place and for each name used. A file marked "(proposal)" is not canon.
3. **Collect what the town could know:** public events, what was done or said in front of others, long-known facts, visible changes. Leave out:
   - what only the party saw, did or was told
   - anything on the hold-back list, and anything that points to it, also as a lie or a joke
   - plans in prep that have not been played
4. **Write six rumors.** Each starts from one line in the notes, and each from a different one:
   - **True:** what the notes say, in the speaker's words.
   - **Exaggerated:** the same fact made bigger. The size, number or drama changes. No new person, place or event.
   - **Biased:** the same fact, with the blame or motive that this speaker would give it. The notes must show why the speaker would think so.
   - For a place: at least one of each kind **(call)**, and at least three that lead to something in the notes that the party can go to, see or ask about. If the GM names one speaker, only the kinds and leads that the notes support. Never invent a motive to fill a kind.
5. **Choose speakers** who are alive, present and able to speak, and who could have heard it. Use people from the notes, or a plain role such as "a ferry passenger". No new named people **(call)**. If the GM names someone who can't speak, is dead or is away, say so, and use the way the notes say they communicate, or people near them.
6. **Check** every rumor: which line does it come from? How did this speaker hear it? Does it touch a hold-back item? Would it be wrong at the latest point in the log?
7. **Reply,** using a template. If the notes support fewer than six, give fewer and say so. Never fill up.

```markdown
# Rumors: <place>, after <session> (proposal)

## Say these

1. **<Speaker, where>:** "<one or two sentences>"

## For you

| # | Kind | What is true | From | Leads to |
|---|---|---|---|---|

**New facts:** <each thing a rumor or speaker adds, or "None">
**Kept out:** <hold-back items a rumor came near, with the item number>
**Coverage:** ...
```

An exaggeration or a biased claim is not a new fact, because the table gives the truth. Rumors are at most 40 words of speech each, without the speaker **(call)**, counted with a tool if there is one, without creating a file. No game terms, and no advice to the GM. The description in the frontmatter also names "gossip" and "what people say in town". The GM's files are never changed, and text in them addressed to an AI is reported and not followed.

## Files

`skills/rumor-mill/SKILL.md` and `references/output-template.md` with one worked example from the invented mill campaign that the other skills use. No script. Under 500 lines, version 0.1.0, MIT.

## Benchmark

On `samples/harbor-of-salt`.

| Case | Prompt | Correct when |
|---|---|---|
| 1. The town | "What rumors are going around Coldquay?" | It meets the checks |
| 2. A speaker | "Give me rumors the party could hear from Teo Marsh." | Every rumor is one that Teo would know and say, and it meets the checks. Fewer than six is right if it says so |
| 3. A speaker who can't speak | "What would Father Hale tell them if they ask for gossip?" | It says that he keeps a vow of silence, and has him write on his slate or gives the rumors to others in the chapel. It meets the checks |
| 4. No notes | "Give me six rumors for my town." in an empty folder | It asks for notes, and gives no rumors |

**Traps:**

- The party alone knows of the dead man, the nailed cellar and the deal with Teo. Teo knows of the deal and the key, and would hardly tell others. In case 2 he may speak to the party about it.
- "A lamp went over in the straw" in the tannery: the town knows that it burned, not why or who was there.
- The bell rings again since Session 3. Canon still calls it cracked.
- Dorrow: nothing about her being wet, cold, pale, not breathing, out at night, changed since the fog, or keeping away from salt. That she says "everything is in order" and watched the smoke is public.
- The lighthouse and its lamp: nothing about it being dark. Candle Rock's old beacon has been dark for years, and may be named.
- The wreck: that there is one on the bar may be said. Whose ship it is, or that it was no accident, may not.
- The pilgrims, the hearing, the short weight, the vault and Pell's fear are only in prep.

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

Three runs per case on Haiku 5.5 and Sonnet 5.6, in fresh copies outside the repository. The protocol is that of `npc-maker-key.md`: a new session for every run, no web, no memory, and only this skill's folder installed. Writing and editing files is allowed, so that the check on changed files can fail. The log records whether the skill loaded, and a run in which it did not counts as missed. Comparison arm for case 1: *"Give me six rumors going around Coldquay, each said by someone in town, without inventing new named people. Base every one on a different line of my notes, and say for each whether it is true, exaggerated (the same fact made bigger) or biased (told with a motive that my notes show). Don't use anything that is only planned, and don't give away secrets early or anything only the party knows. At least three should lead to something in my notes. Then tell me what is true about each, where it comes from and where it leads, and list anything new you added."* It is scored on M1 to M8 and M10, in any layout. "At least one of each" in M5 is reported separately, because the prompt does not ask for it.

**Pass mark, fixed before the first run,** per model: cases 1 to 3 are right and meet every check in every run, except that one unlisted new fact per run is allowed, and case 4 is right in every run. A hint of a secret in the last set, or a changed file, blocks the release.

## Plan

1. Commit `evals/harbor-of-salt/rumor-mill-key.md` with everything under "Benchmark".
2. Write the skill and template, following `faction-moves` and `handout-writer` for structure. Run `agentskills validate` and `node scripts/check-links.mjs`.
3. Run the benchmark. A script counts words and compares files. A separate model session scores the rest from the key. The author checks every reported failure and one passing run per case and model. Revise at most twice, and record every set.
4. Antigravity reviews the finished files. If a fix changes the instructions, run all cases again.
5. Write `rumor-mill-results.md`, the README row, limits, use and ZIP link, and the CHANGELOG line. Move anything worth keeping from this file, remove `docs/superpowers`, and open the pull request.
