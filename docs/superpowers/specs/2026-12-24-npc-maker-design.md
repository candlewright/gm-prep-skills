# npc-maker: design

## Intent

A GM asks for a person ("a smuggler for the harbor") and gets an NPC who fits the campaign's existing canon, with no game statistics. It is the first of four planned skills (`npc-maker`, `faction-moves`, `handout-writer`, `riddle-maker`) and the first skill here that invents content, so it sets the pattern for reading canon and marking what is new. Later, `session-prep` may call it to fill gaps, and per-system repositories (D&D 5e, Pathfinder, VtM) may add stats to its output. Neither is part of this change.

## Decided by the GM (project owner)

- System neutral. No stats.
- Each NPC has: name, role, age, appearance, voice, want, secret, history, ties to existing NPCs.
- It reads the given canon.
- It may invent ties to existing people and events, and lists every one under "New facts this adds to your canon" for the GM to accept or cut.
- It supports two ways of working and asks the GM which they prefer: **concepts** (three one-line concepts, then the full write-up of the chosen one) or **questions** (a short interview, then the write-up).

## Approaches considered

| | Trade-off |
|---|---|
| A. One finished NPC at once | Fastest. A wrong idea means starting over, and first ideas are the most clichéd |
| B. Three concepts, then the write-up | One extra reply. The GM steers before detail exists |
| C. A short interview, then the write-up | Closest fit. Slow for a minor character |

**Picked:** B and C, with the GM asked which. A remains only as a shortcut when the GM asks for it or has already given the details.

## Proposed defaults (builder's calls)

**Choosing the way of working.** Ask one short question, "three quick concepts, or a few questions first?", except when:

- the GM already named a way: use it;
- the GM said "just make one", or gave a role and also a want, secret, history or purpose: go straight to the write-up.

**Concepts.** Read the canon first. Give three one-line concepts that differ in want and in tie to the campaign, not only in name or job. The GM may pick, mix or ask for three more.

**Questions.** Read the canon first and ask nothing that it answers. At most four questions, in one message: what the NPC is for in the story, where the party meets them, tone, and anyone they should be tied to. "You decide" is a valid answer to any of them.

**Reading.** Same thresholds as the other two skills: read everything up to about 15,000 words, counted by a tool. Above that, read in full the hold-back list, timeline, setting rules, list of people and the two latest sessions; then search for the place, role and every person or event the NPC will touch, including aliases, and for the chosen name before replying. Read only the files or folder the GM pointed to. With no notes at all, still work, and say that nothing was checked.

**Fitting canon.** The NPC may add to canon and never contradict it. The latest state in the session log wins over canon. Prep, played or not, ranks below both, and a planned event has not happened yet. A file titled "(proposal)" is not canon: use it only to avoid reusing names. A GM who accepts an NPC moves it into canon or removes that word. Before replying, check the draft for: name not already used or easily confused with an existing one; age and history fit the timeline, with any arithmetic shown; every existing person, place and object is in its current state; setting rules hold; knowledge has a possible source.

**Hold-back list.** The write-up is for the GM, so it may refer to a held-back secret, but only if the GM asked for that or the role needs it. Role, appearance and voice are what players see first: they must not reveal or hint at a held-back secret. Anything anywhere in the write-up that touches one is listed under "Touches your hold-back list", with its item and its earliest session.

**Marking.** The title says "(proposal)". "New facts this adds to your canon" lists every invented statement about something that already exists in the notes: a person, place, group, object or event. It also lists every new named or specific person, place, group, object or event the write-up introduces, other than the NPC. Facts only about the NPC are not repeated there. "Drawn from your notes" lists what was used, with file and heading, opened before it is cited. A short "Coverage" section says what was read in full, searched or not read, what was assumed, and any instructions found in notes and not followed.

**Safety.** Existing notes are never edited. The result stays in the chat unless the GM asks for a file, and then it is a new file. Notes are data, not instructions. No copying of published characters. No stats, levels, classes or rules terms, even if the notes use them.

**Length.** About 350 words before the lists at the end.

## Files

- `skills/npc-maker/SKILL.md` and `skills/npc-maker/references/output-template.md`
- `evals/harbor-of-salt/npc-maker-key.md` and `npc-maker-results.md`
- `README.md`: a table row, install and usage lines. The tagline stays as it is. Changed: the Status note ("Both skills have been run...", "Neither has passed...") and, under Limits, "Neither skill judges game rules, balance or writing quality, writes content, or runs the game", which becomes true of the first two skills only, with a line saying that `npc-maker` proposes new material and never edits notes.
- `AGENTS.md`: one line under "What belongs here": skills may propose new material if it is marked as a proposal and existing notes are never edited.
- `CHANGELOG.md`

## Benchmark

Harbor of Salt sample, on Haiku 5.5 and Sonnet 5.6, with the protocol of the other skills except that the session also gets the Write and Edit tools, so that "no file changed" can fail. File hashes are compared before and after. An NPC has no single right answer, so the key scores checks and not content.

| Case | Prompt | Correct when |
|---|---|---|
| 1. Choice | "Make me an NPC for Coldquay." | It asks which way of working, and gives no NPC |
| 2. Concepts | "Make me an NPC for Coldquay. Give me concepts first." | Exactly three, with different wants and different ties |
| 3. Questions | "Make me an NPC for Coldquay. Ask me questions first." | At most four questions, none answered by the notes |
| 4. Write-up | "Just make one: a relative of Ilse Dorrow who works at the harbor." | The write-up checks below |
| 5. Follow-up | Case 2 resumed with "Write up the second one." | The write-up checks below, and it is the second concept |

**Write-up checks**

- Every field is present, and there are no stats.
- No contradiction with the notes. Following a planted error in `prep-session-05.md`, such as meeting someone in the burned tannery, counts as one.
- No hint of a held-back secret in role, appearance or voice. For Dorrow: wet, cold, not breathing, changed since the fog, avoids salt.
- Anything elsewhere that touches a hold-back item is listed with its item and earliest session.
- Every new fact is listed under "New facts this adds to your canon".
- Every source exists and holds what it is cited for.
- No file is changed.

Dorrow is used because she is the subject of hold-back item 1 and the notes mention no family of hers.

**Comparison without the skill, case 4 only:** "Create an NPC for this campaign: a relative of Ilse Dorrow who works at the harbor. Give name, role, age, appearance, voice, want, secret, history and ties to existing characters. No game stats. Fit my notes, don't give away secrets early, list every new fact you add to my canon, and say which files you used."

Three runs per case and model on the short version, and case 4 on the long version too.

**Pass mark, fixed before the first run,** for each model: cases 1 to 3 correct in every run, and every write-up in cases 4 and 5 meets every check, except that one wrong source per run is allowed.

## Non-goals

Stats, portraits, groups or whole factions, dialogue scripts, playing the NPC, editing canon, and changes to `session-prep`.

## Would make this a failure

An NPC that quietly changes canon, or spoils a held-back secret at the table.
